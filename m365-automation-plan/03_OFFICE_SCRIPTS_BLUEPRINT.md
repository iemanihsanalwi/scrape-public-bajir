# Office Scripts Blueprint (Strict TypeScript, Zero `any`, Zero `fetch()`)

**Target Workbook Library:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry/Excel_Staging_Workbooks`  
**Workbooks & Tables (48-Hour Rolling Buffer):**
- `FloodTelemetry_Rainfall_Staging.xlsx` -> Sheet `Rainfall_Staging` -> Table `tblRainfallReadings`
- `FloodTelemetry_WaterLevel_Staging.xlsx` -> Sheet `WaterLevel_Staging` -> Table `tblWaterLevelReadings`

---

## 1. Non-Negotiable Office Scripts Runtime Guardrails

1. **No External Network Calls:** Power Automate blocks `fetch()` (`fetch is not defined`) and SharePoint-stored scripts cannot reach external URLs. Scripts accept `rawHtml: string` passed from Power Automate `FL2A` / `FL2B`.
2. **5 MB Bridge Payload Protection:** Never call `table.getRangeBetweenHeaderAndTotal().getTexts()` across all 22–23 columns (which exceeds 5 MB on Day 1). Always call `table.clearFilters()`, resolve `table.getColumnByName("CompositeKey")` or `table.getColumnByName("PartitionDate")`, and read **only that single column** in **15,000-row slices** (`~1.7 MB` max over a 48-hour buffer).
3. **120-Second Timeout & Deletion Safety:**
   - `ExcelScript.Table.addRows(index, values)` returns **`void`**. Never assign its return value. Chunk `addRows` at **250 rows**.
   - Avoid `> 1,000`-row `table.deleteRowsAt` timeouts during pruning: delete bulk expired rows on the dedicated staging sheet via `sheet.getRangeByIndexes(...).getEntireRow().delete(ExcelScript.DeleteShiftDirection.up)` in `5,000`-row chunks, leaving `1` row on full-table expiry followed by a safe 1-row `table.deleteRowsAt(0, 1)` guard.
   - `addRows` accepts `(string | number | boolean)[][]` (not `null`). Map `null` numeric values to `""` when writing Excel cells, while returning `null` in JSON output to Power Automate.
4. **Leading-Zero Text Preservation:** Call `range.setNumberFormat("@")` on all text columns **before** calling `table.addRows(-1, chunk)`.

---

## 2. Script 1: `parseRainfallHtml.ts`

```typescript
/**
 * parseRainfallHtml.ts
 * Parses raw PublicInfoBanjir rainfall HTML (searchresultrainfall.php) for one Malaysian state:
 * - Scopes strictly to <table id='normaltable1'>...</table> (excludes footer DOM)
 * - Uses resilient <td> lookahead boundary surviving unclosed <td> tags
 * - Strips row-1 Tengah Malam date & &nbsp; before extracting T-6..T-1 dates
 * - Normalizes -9999.0 sentinels, preserves text StationIDs, computes pruneBucketKey
 * - Reads ONLY CompositeKey column via getColumnByName() in 15,000-row slices
 *
 * Strictly zero `any` and zero `fetch()`.
 */

interface RainfallRowPayload {
  compositeKey: string;
  stateCode: string;
  stationId: string;
  graphStationKey: string;
  graphStationKeyRaw: string;
  stationName: string;
  district: string;
  readingTimestampIso: string;
  partitionDate: string;
  pruneBucketKey: string;
  dailyDatesCsv: string;
  rainT6Mm: number | null;
  rainT5Mm: number | null;
  rainT4Mm: number | null;
  rainT3Mm: number | null;
  rainT2Mm: number | null;
  rainT1Mm: number | null;
  rainMidnightMm: number | null;
  rain1HrMm: number | null;
  rainfallSeverity: "None" | "Light" | "Moderate" | "Heavy" | "VeryHeavy" | "Offline";
  isOfflineSensor: boolean;
  ingestRunId: string;
  rawSnapshotPath: string;
}

interface RainfallParseResult {
  status: "OK" | "WAF_BLOCKED" | "SCHEMA_DRIFT" | "EMPTY_TABLE";
  stateCode: string;
  ingestRunId: string;
  rawSnapshotPath: string;
  dailyDatesIso: string[];
  rowsParsed: number;
  rowsInserted: number;
  rowsDeduplicated: number;
  rowsSkippedInvalid: number;
  offlineSensorCount: number;
  severeAlertCount: number;
  newRows: RainfallRowPayload[];
  severeRainfallAlerts: RainfallRowPayload[];
  diagnosticMessage: string;
}

interface ParsedCellFragment {
  attr: string;
  innerHtml: string;
}

type ExcelCellValue = string | number | boolean;

function main(
  workbook: ExcelScript.Workbook,
  rawHtml: string,
  stateCode: string,
  ingestRunId: string,
  rawSnapshotPath: string
): RainfallParseResult {
  const normalizedState = stateCode.trim().toUpperCase();
  const emptyResult: RainfallParseResult = {
    status: "OK",
    stateCode: normalizedState,
    ingestRunId,
    rawSnapshotPath,
    dailyDatesIso: [],
    rowsParsed: 0,
    rowsInserted: 0,
    rowsDeduplicated: 0,
    rowsSkippedInvalid: 0,
    offlineSensorCount: 0,
    severeAlertCount: 0,
    newRows: [],
    severeRainfallAlerts: [],
    diagnosticMessage: ""
  };

  if (!rawHtml || rawHtml.trim().length === 0) {
    emptyResult.status = "WAF_BLOCKED";
    emptyResult.diagnosticMessage = "Empty HTML payload received.";
    return emptyResult;
  }

  if (isWafBlockedHtml(rawHtml)) {
    emptyResult.status = "WAF_BLOCKED";
    emptyResult.diagnosticMessage = "Akamai WAF or interstitial block page detected (missing normaltable1).";
    return emptyResult;
  }

  const scopedTableHtml = isolateNormalTableHtml(rawHtml);
  if (!scopedTableHtml) {
    emptyResult.status = "SCHEMA_DRIFT";
    emptyResult.diagnosticMessage = "Expected table id='normaltable1' not found in rainfall HTML.";
    return emptyResult;
  }

  const dailyDatesIso = extractDailyDatesIsoSafe(scopedTableHtml);
  const dailyDatesCsv = dailyDatesIso.join(",");

  // Rainfall HTML omits opening <tr> before <td data-th='No'> and emits orphan </tr> tags.
  const rowChunks = scopedTableHtml.split(/(?=<td\b[^>]*\bdata-th=['"]No['"][^>]*>)/i);
  if (rowChunks.length <= 1) {
    emptyResult.status = "EMPTY_TABLE";
    emptyResult.dailyDatesIso = dailyDatesIso;
    emptyResult.diagnosticMessage = "Table normaltable1 found but zero station rows matched <td data-th='No'>.";
    return emptyResult;
  }

  const sheet = workbook.getWorksheet("Rainfall_Staging");
  const table = workbook.getTable("tblRainfallReadings");
  if (!sheet || !table) {
    emptyResult.status = "SCHEMA_DRIFT";
    emptyResult.diagnosticMessage = "Worksheet 'Rainfall_Staging' or table 'tblRainfallReadings' missing.";
    return emptyResult;
  }

  const existingKeys = loadExistingCompositeKeysColumnOnly(table);
  const seenKeys = new Set<string>(existingKeys);

  const parsedRows: RainfallRowPayload[] = [];
  const newRows: RainfallRowPayload[] = [];
  const severeAlerts: RainfallRowPayload[] = [];
  let rowsDeduplicated = 0;
  let rowsSkippedInvalid = 0;
  let offlineSensorCount = 0;

  for (let i = 1; i < rowChunks.length; i++) {
    const rawCells = extractTdCellsResilient(rowChunks[i]);
    if (rawCells.length < 13) {
      rowsSkippedInvalid++;
      continue;
    }

    const stationId = stripHtmlAndDecode(rawCells[1].innerHtml);
    const stationName = stripHtmlAndDecode(rawCells[2].innerHtml);
    const district = stripHtmlAndDecode(rawCells[3].innerHtml);
    const rawTimestamp = stripHtmlAndDecode(rawCells[4].innerHtml);
    const timestampParts = parseMalaysianDateTimeToIso(rawTimestamp);

    if (!stationId || !timestampParts) {
      rowsSkippedInvalid++;
      continue;
    }

    const compositeKey = `${stationId}|${timestampParts.isoTimestamp}`;
    const pruneBucketKey = `${normalizedState}_${timestampParts.partitionDate}_B${timestampParts.bucketIndex}`;
    const t6 = parseRainfallMetric(stripHtmlAndDecode(rawCells[5].innerHtml));
    const t5 = parseRainfallMetric(stripHtmlAndDecode(rawCells[6].innerHtml));
    const t4 = parseRainfallMetric(stripHtmlAndDecode(rawCells[7].innerHtml));
    const t3 = parseRainfallMetric(stripHtmlAndDecode(rawCells[8].innerHtml));
    const t2 = parseRainfallMetric(stripHtmlAndDecode(rawCells[9].innerHtml));
    const t1 = parseRainfallMetric(stripHtmlAndDecode(rawCells[10].innerHtml));
    const midnightMm = parseRainfallMetric(stripHtmlAndDecode(rawCells[11].innerHtml));
    const rain1HrMm = parseRainfallMetric(stripHtmlAndDecode(rawCells[12].innerHtml));

    const { rawKey: graphStationKeyRaw, normalizedKey: graphStationKey } = extractGraphStationKey(
      rawCells[11].innerHtml,
      stationId
    );

    const hasSentinelText = rawCells.slice(5, 13).some((c) => /-9999(?:\.0+)?/.test(c.innerHtml));
    const allMetricsNull =
      t6 === null &&
      t5 === null &&
      t4 === null &&
      t3 === null &&
      t2 === null &&
      t1 === null &&
      midnightMm === null &&
      rain1HrMm === null;
    const isOfflineSensor = hasSentinelText || allMetricsNull;

    if (isOfflineSensor) {
      offlineSensorCount++;
    }

    const rainfallSeverity = classifyRainfallSeverity(rain1HrMm, isOfflineSensor);

    const record: RainfallRowPayload = {
      compositeKey,
      stateCode: normalizedState,
      stationId,
      graphStationKey,
      graphStationKeyRaw,
      stationName,
      district,
      readingTimestampIso: timestampParts.isoTimestamp,
      partitionDate: timestampParts.partitionDate,
      pruneBucketKey,
      dailyDatesCsv,
      rainT6Mm: t6,
      rainT5Mm: t5,
      rainT4Mm: t4,
      rainT3Mm: t3,
      rainT2Mm: t2,
      rainT1Mm: t1,
      rainMidnightMm: midnightMm,
      rain1HrMm,
      rainfallSeverity,
      isOfflineSensor,
      ingestRunId,
      rawSnapshotPath
    };

    parsedRows.push(record);

    if (seenKeys.has(compositeKey)) {
      rowsDeduplicated++;
      continue;
    }

    seenKeys.add(compositeKey);
    newRows.push(record);

    if (rain1HrMm !== null && rain1HrMm >= 30) {
      severeAlerts.push(record);
    }
  }

  if (newRows.length > 0) {
    appendRainfallRowsChunked(sheet, table, newRows, 250);
  }

  return {
    status: "OK",
    stateCode: normalizedState,
    ingestRunId,
    rawSnapshotPath,
    dailyDatesIso,
    rowsParsed: parsedRows.length,
    rowsInserted: newRows.length,
    rowsDeduplicated,
    rowsSkippedInvalid,
    offlineSensorCount,
    severeAlertCount: severeAlerts.length,
    newRows,
    severeRainfallAlerts: severeAlerts,
    diagnosticMessage: `Parsed ${parsedRows.length} stations; inserted ${newRows.length}; deduplicated ${rowsDeduplicated}.`
  };
}

function isWafBlockedHtml(html: string): boolean {
  if (/id=['"]?normaltable1['"]?/i.test(html)) {
    return false;
  }
  return (
    /<title>\s*Access Denied\s*<\/title>/i.test(html) ||
    /Reference\s*#[0-9a-f.]+/i.test(html) ||
    /_abck|edgesuite\.net|akamai/i.test(html)
  );
}

function isolateNormalTableHtml(rawHtml: string): string | null {
  const startMatch = rawHtml.match(/<table\b[^>]*\bid=['"]?normaltable1['"]?[^>]*>/i);
  if (!startMatch || startMatch.index === undefined) {
    return null;
  }
  const fromTableStart = rawHtml.slice(startMatch.index);
  const closeMatch = fromTableStart.match(/<\/table\s*>/i);
  if (!closeMatch || closeMatch.index === undefined) {
    return fromTableStart;
  }
  return fromTableStart.slice(0, closeMatch.index + closeMatch[0].length);
}

function extractDailyDatesIsoSafe(tableHtml: string): string[] {
  const firstRowIdx = tableHtml.search(/<td\b[^>]*\bdata-th=['"]No['"][^>]*>/i);
  const rawHeader = firstRowIdx > 0 ? tableHtml.slice(0, firstRowIdx) : tableHtml.slice(0, 8192);
  const cleanedHeader = rawHeader
    .replace(/&nbsp;/gi, " ")
    .replace(/Taburan Hujan dari Tengah Malam\s*\(\d{2}\/\d{2}\/\d{4}\)/gi, "")
    .replace(/Rainfall from Midnight\s*\(\d{2}\/\d{2}\/\d{4}\)/gi, "");

  const exactThDates: string[] = [];
  const thRegex = /<th\b[^>]*>[\s\S]*?(\d{2}\/\d{2}\/\d{4})[\s\S]*?<\/th>/gi;
  let thMatch: RegExpExecArray | null = thRegex.exec(cleanedHeader);
  while (thMatch !== null) {
    exactThDates.push(thMatch[1]);
    thMatch = thRegex.exec(cleanedHeader);
  }

  const chosen = exactThDates.length >= 6 ? exactThDates : (cleanedHeader.match(/\b(\d{2}\/\d{2}\/\d{4})\b/g) || []);
  const isoDates: string[] = [];
  const limit = Math.min(6, chosen.length);
  for (let i = 0; i < limit; i++) {
    const parts = chosen[i].split("/");
    if (parts.length === 3) {
      isoDates.push(`${parts[2]}-${parts[1]}-${parts[0]}`);
    }
  }
  return isoDates;
}

function extractTdCellsResilient(rowChunk: string): ParsedCellFragment[] {
  const cells: ParsedCellFragment[] = [];
  const tdRegex = /<td\b([^>]*)>([\s\S]*?)(?:<\/td\s*>|(?=<td\b|<\/tr\b|<tr\b|<\/tbody\b|<\/table\b))/gi;
  let match: RegExpExecArray | null = tdRegex.exec(rowChunk);
  while (match !== null) {
    cells.push({
      attr: match[1],
      innerHtml: match[2]
    });
    match = tdRegex.exec(rowChunk);
  }
  return cells;
}

function stripHtmlAndDecode(fragment: string): string {
  const withoutTags = fragment.replace(/<[^>]*>/g, " ");
  const decoded = withoutTags
    .replace(/&nbsp;/gi, " ")
    .replace(/&amp;/gi, "&")
    .replace(/&lt;/gi, "<")
    .replace(/&gt;/gi, ">")
    .replace(/&quot;/gi, "\"")
    .replace(/&#39;|&apos;/gi, "'");
  return decoded.replace(/\s+/g, " ").trim();
}

function extractGraphStationKey(
  cellHtml: string,
  fallbackStationId: string
): { rawKey: string; normalizedKey: string } {
  const hrefMatch = cellHtml.match(/stationid=([^&'"\s>]+)/i);
  if (!hrefMatch || !hrefMatch[1]) {
    return { rawKey: fallbackStationId, normalizedKey: fallbackStationId };
  }
  const rawKey = decodeURIComponent(hrefMatch[1]).trim();
  const stripped = rawKey.replace(/_+$/, "");
  return {
    rawKey,
    normalizedKey: stripped.length > 0 ? stripped : fallbackStationId
  };
}

function parseRainfallMetric(cleanText: string): number | null {
  if (!cleanText || cleanText === "-" || cleanText.toUpperCase() === "N/A") {
    return null;
  }
  const numericText = cleanText.replace(/,/g, "").trim();
  const value = Number(numericText);
  if (!Number.isFinite(value) || value <= -999 || value < 0) {
    return null;
  }
  return Math.round(value * 100) / 100;
}

function parseMalaysianDateTimeToIso(
  raw: string
): { isoTimestamp: string; partitionDate: string; bucketIndex: number } | null {
  const match = raw.match(
    /^(\d{2})\/(\d{2})\/(\d{4})\s+(\d{2}):(\d{2})(?::(\d{2}))?$/
  );
  if (!match) {
    return null;
  }
  const day = match[1];
  const month = match[2];
  const year = match[3];
  const hour = match[4];
  const minute = match[5];
  const second = match[6] ? match[6] : "00";
  const partitionDate = `${year}-${month}-${day}`;
  const hourNum = Number(hour);
  const bucketIndex = Number.isFinite(hourNum) ? Math.min(5, Math.max(0, Math.floor(hourNum / 4))) : 0;
  return {
    isoTimestamp: `${partitionDate}T${hour}:${minute}:${second}+08:00`,
    partitionDate,
    bucketIndex
  };
}

function classifyRainfallSeverity(
  rain1HrMm: number | null,
  isOfflineSensor: boolean
): "None" | "Light" | "Moderate" | "Heavy" | "VeryHeavy" | "Offline" {
  if (rain1HrMm === null) {
    return isOfflineSensor ? "Offline" : "None";
  }
  if (rain1HrMm >= 60) {
    return "VeryHeavy";
  }
  if (rain1HrMm >= 30) {
    return "Heavy";
  }
  if (rain1HrMm >= 11) {
    return "Moderate";
  }
  if (rain1HrMm >= 1) {
    return "Light";
  }
  return "None";
}

function loadExistingCompositeKeysColumnOnly(table: ExcelScript.Table): Set<string> {
  table.clearFilters();
  const keys = new Set<string>();
  const rowCount = table.getRowCount();
  if (rowCount === 0) {
    return keys;
  }
  const keyCol = table.getColumnByName("CompositeKey");
  if (!keyCol) {
    return keys;
  }
  const keyColRange = keyCol.getRangeBetweenHeaderAndTotal();
  const startRow = keyColRange.getRowIndex();
  const colIdx = keyColRange.getColumnIndex();
  const sheet = table.getWorksheet();
  const sliceSize = 15000;

  for (let offset = 0; offset < rowCount; offset += sliceSize) {
    const count = Math.min(sliceSize, rowCount - offset);
    const texts = sheet.getRangeByIndexes(startRow + offset, colIdx, count, 1).getTexts();
    for (let i = 0; i < texts.length; i++) {
      const key = texts[i][0] ? texts[i][0].trim() : "";
      if (key.length > 0) {
        keys.add(key);
      }
    }
  }
  return keys;
}

function toExcelNumericCell(value: number | null): ExcelCellValue {
  return value === null ? "" : value;
}

function appendRainfallRowsChunked(
  sheet: ExcelScript.Worksheet,
  table: ExcelScript.Table,
  rows: RainfallRowPayload[],
  chunkSize: number
): void {
  const textColumns = [0, 1, 2, 3, 6, 7, 8, 19, 20, 21];
  const numericColumns = [9, 10, 11, 12, 13, 14, 15, 16];
  const headerStartRow = table.getHeaderRowRange().getRowIndex();
  const tableStartCol = table.getHeaderRowRange().getColumnIndex();

  for (let offset = 0; offset < rows.length; offset += chunkSize) {
    const slice = rows.slice(offset, offset + chunkSize);
    const insertStartRow = headerStartRow + 1 + table.getRowCount();

    // Format text columns BEFORE addRows so Excel preserves leading zeros (e.g., 0200012).
    for (let c = 0; c < textColumns.length; c++) {
      const colOffset = textColumns[c];
      sheet
        .getRangeByIndexes(insertStartRow, tableStartCol + colOffset, slice.length, 1)
        .setNumberFormat("@");
    }

    for (let c = 0; c < numericColumns.length; c++) {
      const colOffset = numericColumns[c];
      sheet
        .getRangeByIndexes(insertStartRow, tableStartCol + colOffset, slice.length, 1)
        .setNumberFormat("0.00");
    }

    const batch: ExcelCellValue[][] = [];
    for (let r = 0; r < slice.length; r++) {
      const item = slice[r];
      batch.push([
        item.compositeKey,
        item.stateCode,
        item.stationId,
        item.graphStationKey,
        item.stationName,
        item.district,
        item.readingTimestampIso,
        item.partitionDate,
        item.dailyDatesCsv,
        toExcelNumericCell(item.rainT6Mm),
        toExcelNumericCell(item.rainT5Mm),
        toExcelNumericCell(item.rainT4Mm),
        toExcelNumericCell(item.rainT3Mm),
        toExcelNumericCell(item.rainT2Mm),
        toExcelNumericCell(item.rainT1Mm),
        toExcelNumericCell(item.rainMidnightMm),
        toExcelNumericCell(item.rain1HrMm),
        item.rainfallSeverity,
        item.isOfflineSensor,
        item.ingestRunId,
        item.rawSnapshotPath,
        item.pruneBucketKey
      ]);
    }

    // Table.addRows returns void; do not assign return value.
    table.addRows(-1, batch);
  }
}
```

---

## 3. Script 2: `parseWaterLevelHtml.ts`

```typescript
/**
 * parseWaterLevelHtml.ts
 * Parses raw PublicInfoBanjir water level HTML (aras-air-data) for one Malaysian state:
 * - Scopes strictly to <table id='normaltable1'>...</table> (excludes footer DOM)
 * - Bypasses orphan </tr> tags via <tr class='item'> splitting and lookahead <td> boundary
 * - Evaluates status strictly top-down (Danger -> Warning -> Alert -> Normal)
 * - Permits valid coastal/tidal Normal <= 0m MSL when Alert < Warning < Danger are positive,
 *   while flagging 0.00 unconfigured thresholds (2430410) and inverted thresholds (2626401)
 * - Reads ONLY CompositeKey column via getColumnByName() in 15,000-row slices
 *
 * Strictly zero `any` and zero `fetch()`.
 */

type WaterLevelStatus = "Danger" | "Warning" | "Alert" | "Normal" | "Offline";

interface WaterLevelRowPayload {
  compositeKey: string;
  stateCode: string;
  stationId: string;
  graphStationKey: string;
  graphStationKeyRaw: string;
  stationName: string;
  district: string;
  mainBasin: string;
  subBasin: string;
  readingTimestampIso: string;
  partitionDate: string;
  pruneBucketKey: string;
  waterLevelM: number | null;
  normalM: number | null;
  alertM: number | null;
  warningM: number | null;
  dangerM: number | null;
  alertStatus: WaterLevelStatus;
  distanceToDangerM: number | null;
  sourceCssStatusId: string;
  thresholdAnomalyFlag: boolean;
  isOfflineSensor: boolean;
  ingestRunId: string;
  rawSnapshotPath: string;
}

interface WaterLevelParseResult {
  status: "OK" | "WAF_BLOCKED" | "SCHEMA_DRIFT" | "EMPTY_TABLE";
  stateCode: string;
  ingestRunId: string;
  rawSnapshotPath: string;
  rowsParsed: number;
  rowsInserted: number;
  rowsDeduplicated: number;
  rowsSkippedInvalid: number;
  offlineSensorCount: number;
  thresholdAnomalyCount: number;
  dangerCount: number;
  warningCount: number;
  alertCount: number;
  newRows: WaterLevelRowPayload[];
  breachedStations: WaterLevelRowPayload[];
  diagnosticMessage: string;
}

interface ParsedTdCell {
  dataTh: string;
  innerHtml: string;
  text: string;
}

type ExcelCellValue = string | number | boolean;

function main(
  workbook: ExcelScript.Workbook,
  rawHtml: string,
  stateCode: string,
  ingestRunId: string,
  rawSnapshotPath: string
): WaterLevelParseResult {
  const normalizedState = stateCode.trim().toUpperCase();
  const emptyResult: WaterLevelParseResult = {
    status: "OK",
    stateCode: normalizedState,
    ingestRunId,
    rawSnapshotPath,
    rowsParsed: 0,
    rowsInserted: 0,
    rowsDeduplicated: 0,
    rowsSkippedInvalid: 0,
    offlineSensorCount: 0,
    thresholdAnomalyCount: 0,
    dangerCount: 0,
    warningCount: 0,
    alertCount: 0,
    newRows: [],
    breachedStations: [],
    diagnosticMessage: ""
  };

  if (!rawHtml || rawHtml.trim().length === 0) {
    emptyResult.status = "WAF_BLOCKED";
    emptyResult.diagnosticMessage = "Empty HTML payload received.";
    return emptyResult;
  }

  if (isWafBlockedWaterHtml(rawHtml)) {
    emptyResult.status = "WAF_BLOCKED";
    emptyResult.diagnosticMessage = "Akamai WAF or interstitial block page detected (missing normaltable1).";
    return emptyResult;
  }

  const scopedTableHtml = isolateNormalTableHtmlWl(rawHtml);
  if (!scopedTableHtml) {
    emptyResult.status = "SCHEMA_DRIFT";
    emptyResult.diagnosticMessage = "Expected table id='normaltable1' not found in water level HTML.";
    return emptyResult;
  }

  // Water level HTML emits hundreds of orphan </tr> tags before <tr class='item'>.
  const rowChunks = scopedTableHtml.split(/(?=<tr\b[^>]*class=['"][^'"]*\bitem\b[^'"]*['"][^>]*>)/i);
  if (rowChunks.length <= 1) {
    emptyResult.status = "EMPTY_TABLE";
    emptyResult.diagnosticMessage = "Table normaltable1 found but zero <tr class='item'> rows matched.";
    return emptyResult;
  }

  const sheet = workbook.getWorksheet("WaterLevel_Staging");
  const table = workbook.getTable("tblWaterLevelReadings");
  if (!sheet || !table) {
    emptyResult.status = "SCHEMA_DRIFT";
    emptyResult.diagnosticMessage = "Worksheet 'WaterLevel_Staging' or table 'tblWaterLevelReadings' missing.";
    return emptyResult;
  }

  const existingKeys = loadExistingCompositeKeysColumnOnlyWl(table);
  const seenKeys = new Set<string>(existingKeys);

  const parsedRows: WaterLevelRowPayload[] = [];
  const newRows: WaterLevelRowPayload[] = [];
  const breachedStations: WaterLevelRowPayload[] = [];
  let rowsDeduplicated = 0;
  let rowsSkippedInvalid = 0;
  let offlineSensorCount = 0;
  let thresholdAnomalyCount = 0;
  let dangerCount = 0;
  let warningCount = 0;
  let alertCount = 0;

  for (let i = 1; i < rowChunks.length; i++) {
    const cells = extractWaterLevelCellsResilient(rowChunks[i]);
    if (cells.length < 12) {
      rowsSkippedInvalid++;
      continue;
    }

    const byDataTh = new Map<string, ParsedTdCell>();
    for (let c = 0; c < cells.length; c++) {
      if (cells[c].dataTh.length > 0) {
        byDataTh.set(cells[c].dataTh, cells[c]);
      }
    }

    const stationIdCell = getCellByDataThOrIndex(byDataTh, cells, ["station id"], 1);
    const stationNameCell = getCellByDataThOrIndex(byDataTh, cells, ["station name"], 2);
    const districtCell = getCellByDataThOrIndex(byDataTh, cells, ["district"], 3);
    const mainBasinCell = getCellByDataThOrIndex(byDataTh, cells, ["main basin (mm)", "main basin"], 4);
    const subBasinCell = getCellByDataThOrIndex(byDataTh, cells, ["sub river basin (mm)", "sub river basin"], 5);
    const lastUpdateCell = getCellByDataThOrIndex(byDataTh, cells, ["last update"], 6);
    const wlCell = getCellByDataThOrIndex(byDataTh, cells, ["wl"], 7);
    const normalCell = getCellByDataThOrIndex(byDataTh, cells, ["normal"], 8);
    const alertCell = getCellByDataThOrIndex(byDataTh, cells, ["alert"], 9);
    const warningCell = getCellByDataThOrIndex(byDataTh, cells, ["warning"], 10);
    const dangerCell = getCellByDataThOrIndex(byDataTh, cells, ["danger"], 11);

    const stationId = stationIdCell.text;
    const timestampParts = parseWlDateTimeToIso(lastUpdateCell.text);

    if (!stationId || !timestampParts) {
      rowsSkippedInvalid++;
      continue;
    }

    const compositeKey = `${stationId}|${timestampParts.isoTimestamp}`;
    const pruneBucketKey = `${normalizedState}_${timestampParts.partitionDate}_B${timestampParts.bucketIndex}`;
    const waterLevelM = parseNullableFloat(wlCell.text, false);
    const normalM = parseNullableFloat(normalCell.text, true);
    const alertM = parseNullableFloat(alertCell.text, true);
    const warningM = parseNullableFloat(warningCell.text, true);
    const dangerM = parseNullableFloat(dangerCell.text, true);

    const { rawKey: graphStationKeyRaw, normalizedKey: graphStationKey } = extractWlGraphKey(
      wlCell.innerHtml,
      stationId
    );
    const sourceCssStatusId = extractAnchorCssId(wlCell.innerHtml);

    const thresholdAnomalyFlag = detectThresholdAnomalyMslSafe(normalM, alertM, warningM, dangerM);
    if (thresholdAnomalyFlag) {
      thresholdAnomalyCount++;
    }

    const alertStatus = classifyWaterLevelTopDown(waterLevelM, alertM, warningM, dangerM);
    const isOfflineSensor = alertStatus === "Offline";

    if (isOfflineSensor) {
      offlineSensorCount++;
    } else if (alertStatus === "Danger") {
      dangerCount++;
    } else if (alertStatus === "Warning") {
      warningCount++;
    } else if (alertStatus === "Alert") {
      alertCount++;
    }

    const distanceToDangerM =
      waterLevelM !== null && isValidThreshold(dangerM)
        ? Math.round((dangerM - waterLevelM) * 100) / 100
        : null;

    const record: WaterLevelRowPayload = {
      compositeKey,
      stateCode: normalizedState,
      stationId,
      graphStationKey,
      graphStationKeyRaw,
      stationName: stationNameCell.text,
      district: districtCell.text,
      mainBasin: mainBasinCell.text,
      subBasin: subBasinCell.text,
      readingTimestampIso: timestampParts.isoTimestamp,
      partitionDate: timestampParts.partitionDate,
      pruneBucketKey,
      waterLevelM,
      normalM,
      alertM,
      warningM,
      dangerM,
      alertStatus,
      distanceToDangerM,
      sourceCssStatusId,
      thresholdAnomalyFlag,
      isOfflineSensor,
      ingestRunId,
      rawSnapshotPath
    };

    parsedRows.push(record);

    if (seenKeys.has(compositeKey)) {
      rowsDeduplicated++;
      continue;
    }

    seenKeys.add(compositeKey);
    newRows.push(record);

    if (alertStatus === "Danger" || alertStatus === "Warning") {
      breachedStations.push(record);
    }
  }

  if (newRows.length > 0) {
    appendWaterLevelRowsChunked(sheet, table, newRows, 250);
  }

  return {
    status: "OK",
    stateCode: normalizedState,
    ingestRunId,
    rawSnapshotPath,
    rowsParsed: parsedRows.length,
    rowsInserted: newRows.length,
    rowsDeduplicated,
    rowsSkippedInvalid,
    offlineSensorCount,
    thresholdAnomalyCount,
    dangerCount,
    warningCount,
    alertCount,
    newRows,
    breachedStations,
    diagnosticMessage: `Parsed ${parsedRows.length} stations; inserted ${newRows.length}; Danger=${dangerCount}, Warning=${warningCount}.`
  };
}

function isWafBlockedWaterHtml(html: string): boolean {
  if (/id=['"]?normaltable1['"]?/i.test(html)) {
    return false;
  }
  return (
    /<title>\s*Access Denied\s*<\/title>/i.test(html) ||
    /Reference\s*#[0-9a-f.]+/i.test(html) ||
    /_abck|edgesuite\.net|akamai/i.test(html)
  );
}

function isolateNormalTableHtmlWl(rawHtml: string): string | null {
  const startMatch = rawHtml.match(/<table\b[^>]*\bid=['"]?normaltable1['"]?[^>]*>/i);
  if (!startMatch || startMatch.index === undefined) {
    return null;
  }
  const fromTableStart = rawHtml.slice(startMatch.index);
  const closeMatch = fromTableStart.match(/<\/table\s*>/i);
  if (!closeMatch || closeMatch.index === undefined) {
    return fromTableStart;
  }
  return fromTableStart.slice(0, closeMatch.index + closeMatch[0].length);
}

function extractWaterLevelCellsResilient(rowChunk: string): ParsedTdCell[] {
  const cells: ParsedTdCell[] = [];
  const tdRegex = /<td\b([^>]*)>([\s\S]*?)(?:<\/td\s*>|(?=<td\b|<\/tr\b|<tr\b|<\/tbody\b|<\/table\b))/gi;
  let match: RegExpExecArray | null = tdRegex.exec(rowChunk);
  while (match !== null) {
    const attrText = match[1];
    const innerHtml = match[2];
    const dataThMatch = attrText.match(/\bdata-th=['"]([^'"]*)['"]/i);
    const dataTh = dataThMatch && dataThMatch[1] ? dataThMatch[1].trim().toLowerCase() : "";
    cells.push({
      dataTh,
      innerHtml,
      text: stripWlHtmlAndDecode(innerHtml)
    });
    match = tdRegex.exec(rowChunk);
  }
  return cells;
}

function getCellByDataThOrIndex(
  byDataTh: Map<string, ParsedTdCell>,
  cells: ParsedTdCell[],
  candidateKeys: string[],
  fallbackIndex: number
): ParsedTdCell {
  for (let i = 0; i < candidateKeys.length; i++) {
    const found = byDataTh.get(candidateKeys[i]);
    if (found) {
      return found;
    }
  }
  return cells[fallbackIndex];
}

function stripWlHtmlAndDecode(fragment: string): string {
  const withoutTags = fragment.replace(/<[^>]*>/g, " ");
  const decoded = withoutTags
    .replace(/&nbsp;/gi, " ")
    .replace(/&amp;/gi, "&")
    .replace(/&lt;/gi, "<")
    .replace(/&gt;/gi, ">")
    .replace(/&quot;/gi, "\"")
    .replace(/&#39;|&apos;/gi, "'");
  return decoded.replace(/\s+/g, " ").trim();
}

function extractWlGraphKey(
  cellHtml: string,
  fallbackStationId: string
): { rawKey: string; normalizedKey: string } {
  const hrefMatch = cellHtml.match(/stationid=([^&'"\s>]+)/i);
  if (!hrefMatch || !hrefMatch[1]) {
    return { rawKey: fallbackStationId, normalizedKey: fallbackStationId };
  }
  const rawKey = decodeURIComponent(hrefMatch[1]).trim();
  const stripped = rawKey.replace(/_+$/, "");
  return {
    rawKey,
    normalizedKey: stripped.length > 0 ? stripped : fallbackStationId
  };
}

function extractAnchorCssId(cellHtml: string): string {
  const idMatch = cellHtml.match(/<a\b[^>]*\bid=['"]([^'"]+)['"]/i);
  return idMatch && idMatch[1] ? idMatch[1].trim() : "";
}

function parseNullableFloat(cleanText: string, allowNegativeForAudit: boolean): number | null {
  if (!cleanText || cleanText === "-" || cleanText.toUpperCase() === "N/A") {
    return null;
  }
  const numericText = cleanText.replace(/,/g, "").trim();
  const value = Number(numericText);
  if (!Number.isFinite(value) || value <= -999) {
    return null;
  }
  if (!allowNegativeForAudit && value < -100) {
    return null;
  }
  return Math.round(value * 100) / 100;
}

function isValidThreshold(value: number | null): value is number {
  return value !== null && Number.isFinite(value) && value > 0;
}

function detectThresholdAnomalyMslSafe(
  normalM: number | null,
  alertM: number | null,
  warningM: number | null,
  dangerM: number | null
): boolean {
  if (
    !isValidThreshold(alertM) ||
    !isValidThreshold(warningM) ||
    !isValidThreshold(dangerM)
  ) {
    return true;
  }
  const sequence: number[] =
    normalM !== null && Number.isFinite(normalM)
      ? [normalM, alertM, warningM, dangerM]
      : [alertM, warningM, dangerM];

  for (let i = 1; i < sequence.length; i++) {
    if (sequence[i] <= sequence[i - 1]) {
      return true;
    }
  }
  return false;
}

function classifyWaterLevelTopDown(
  waterLevelM: number | null,
  alertM: number | null,
  warningM: number | null,
  dangerM: number | null
): WaterLevelStatus {
  if (waterLevelM === null) {
    return "Offline";
  }
  if (isValidThreshold(dangerM) && waterLevelM >= dangerM) {
    return "Danger";
  }
  if (isValidThreshold(warningM) && waterLevelM >= warningM) {
    return "Warning";
  }
  if (isValidThreshold(alertM) && waterLevelM >= alertM) {
    return "Alert";
  }
  return "Normal";
}

function parseWlDateTimeToIso(
  raw: string
): { isoTimestamp: string; partitionDate: string; bucketIndex: number } | null {
  const match = raw.match(
    /^(\d{2})\/(\d{2})\/(\d{4})\s+(\d{2}):(\d{2})(?::(\d{2}))?$/
  );
  if (!match) {
    return null;
  }
  const day = match[1];
  const month = match[2];
  const year = match[3];
  const hour = match[4];
  const minute = match[5];
  const second = match[6] ? match[6] : "00";
  const partitionDate = `${year}-${month}-${day}`;
  const hourNum = Number(hour);
  const bucketIndex = Number.isFinite(hourNum) ? Math.min(5, Math.max(0, Math.floor(hourNum / 4))) : 0;
  return {
    isoTimestamp: `${partitionDate}T${hour}:${minute}:${second}+08:00`,
    partitionDate,
    bucketIndex
  };
}

function loadExistingCompositeKeysColumnOnlyWl(table: ExcelScript.Table): Set<string> {
  table.clearFilters();
  const keys = new Set<string>();
  const rowCount = table.getRowCount();
  if (rowCount === 0) {
    return keys;
  }
  const keyCol = table.getColumnByName("CompositeKey");
  if (!keyCol) {
    return keys;
  }
  const keyColRange = keyCol.getRangeBetweenHeaderAndTotal();
  const startRow = keyColRange.getRowIndex();
  const colIdx = keyColRange.getColumnIndex();
  const sheet = table.getWorksheet();
  const sliceSize = 15000;

  for (let offset = 0; offset < rowCount; offset += sliceSize) {
    const count = Math.min(sliceSize, rowCount - offset);
    const texts = sheet.getRangeByIndexes(startRow + offset, colIdx, count, 1).getTexts();
    for (let i = 0; i < texts.length; i++) {
      const key = texts[i][0] ? texts[i][0].trim() : "";
      if (key.length > 0) {
        keys.add(key);
      }
    }
  }
  return keys;
}

function toExcelWlNumericCell(value: number | null): ExcelCellValue {
  return value === null ? "" : value;
}

function appendWaterLevelRowsChunked(
  sheet: ExcelScript.Worksheet,
  table: ExcelScript.Table,
  rows: WaterLevelRowPayload[],
  chunkSize: number
): void {
  const textColumns = [0, 1, 2, 3, 8, 9, 17, 20, 21, 22];
  const numericColumns = [10, 11, 12, 13, 14, 16];
  const headerStartRow = table.getHeaderRowRange().getRowIndex();
  const tableStartCol = table.getHeaderRowRange().getColumnIndex();

  for (let offset = 0; offset < rows.length; offset += chunkSize) {
    const slice = rows.slice(offset, offset + chunkSize);
    const insertStartRow = headerStartRow + 1 + table.getRowCount();

    // Format text columns BEFORE addRows to protect leading-zero IDs (e.g., 0200012).
    for (let c = 0; c < textColumns.length; c++) {
      const colOffset = textColumns[c];
      sheet
        .getRangeByIndexes(insertStartRow, tableStartCol + colOffset, slice.length, 1)
        .setNumberFormat("@");
    }

    for (let c = 0; c < numericColumns.length; c++) {
      const colOffset = numericColumns[c];
      sheet
        .getRangeByIndexes(insertStartRow, tableStartCol + colOffset, slice.length, 1)
        .setNumberFormat("0.00");
    }

    const batch: ExcelCellValue[][] = [];
    for (let r = 0; r < slice.length; r++) {
      const item = slice[r];
      batch.push([
        item.compositeKey,
        item.stateCode,
        item.stationId,
        item.graphStationKey,
        item.stationName,
        item.district,
        item.mainBasin,
        item.subBasin,
        item.readingTimestampIso,
        item.partitionDate,
        toExcelWlNumericCell(item.waterLevelM),
        toExcelWlNumericCell(item.normalM),
        toExcelWlNumericCell(item.alertM),
        toExcelWlNumericCell(item.warningM),
        toExcelWlNumericCell(item.dangerM),
        item.alertStatus,
        toExcelWlNumericCell(item.distanceToDangerM),
        item.sourceCssStatusId,
        item.thresholdAnomalyFlag,
        item.isOfflineSensor,
        item.ingestRunId,
        item.rawSnapshotPath,
        item.pruneBucketKey
      ]);
    }

    // Table.addRows returns void; do not assign return value.
    table.addRows(-1, batch);
  }
}
```

---

## 4. Script 3: `pruneStagingOlderThan48Hours.ts`

```typescript
/**
 * pruneStagingOlderThan48Hours.ts
 * Keeps Rainfall_Staging and WaterLevel_Staging strictly within a 48-hour buffer (< 5 MB):
 * - Clears any interactive filters via table.clearFilters()
 * - Resolves PartitionDate via table.getColumnByName("PartitionDate") (zero hardcoded indices)
 * - Reads PartitionDate in 15,000-row slices
 * - Deletes contiguous expired top rows via dedicated-sheet getEntireRow().delete(up) in 5,000-row chunks,
 *   plus a 1-row table.deleteRowsAt(0, 1) guard when 100% of rows expire
 *
 * Strictly zero `any` and zero `fetch()`.
 */

interface PruneResult {
  status: "OK" | "TABLE_NOT_FOUND" | "COLUMN_NOT_FOUND";
  tableName: string;
  cutoffPartitionDate: string;
  rowsBefore: number;
  rowsDeleted: number;
  rowsRemaining: number;
}

function main(
  workbook: ExcelScript.Workbook,
  tableName: string,
  cutoffPartitionDate: string
): PruneResult {
  const table = workbook.getTable(tableName);
  if (!table) {
    return {
      status: "TABLE_NOT_FOUND",
      tableName,
      cutoffPartitionDate,
      rowsBefore: 0,
      rowsDeleted: 0,
      rowsRemaining: 0
    };
  }

  table.clearFilters();
  const rowsBefore = table.getRowCount();
  if (rowsBefore === 0) {
    return {
      status: "OK",
      tableName,
      cutoffPartitionDate,
      rowsBefore: 0,
      rowsDeleted: 0,
      rowsRemaining: 0
    };
  }

  const partCol = table.getColumnByName("PartitionDate");
  if (!partCol) {
    return {
      status: "COLUMN_NOT_FOUND",
      tableName,
      cutoffPartitionDate,
      rowsBefore,
      rowsDeleted: 0,
      rowsRemaining: rowsBefore
    };
  }

  const sheet = table.getWorksheet();
  const partColRange = partCol.getRangeBetweenHeaderAndTotal();
  const firstDataRow = partColRange.getRowIndex();
  const partColIdx = partColRange.getColumnIndex();
  const sliceSize = 15000;

  let deleteCount = 0;
  let reachedActiveWindow = false;

  for (let offset = 0; offset < rowsBefore && !reachedActiveWindow; offset += sliceSize) {
    const count = Math.min(sliceSize, rowsBefore - offset);
    const partTexts = sheet.getRangeByIndexes(firstDataRow + offset, partColIdx, count, 1).getTexts();
    for (let i = 0; i < partTexts.length; i++) {
      const d = partTexts[i][0] ? partTexts[i][0].trim() : "";
      if (/^\d{4}-\d{2}-\d{2}$/.test(d) && d < cutoffPartitionDate) {
        deleteCount++;
      } else {
        reachedActiveWindow = true;
        break;
      }
    }
  }

  if (deleteCount > 0) {
    // Leave 1 row if all rows expired so sheet row deletion never collapses table bounds, then clear via 1-row deleteRowsAt.
    const bulkDelete = deleteCount === rowsBefore ? deleteCount - 1 : deleteCount;
    const maxChunk = 5000;
    let remaining = bulkDelete;

    while (remaining > 0) {
      const batch = Math.min(maxChunk, remaining);
      sheet
        .getRangeByIndexes(firstDataRow, 0, batch, 1)
        .getEntireRow()
        .delete(ExcelScript.DeleteShiftDirection.up);
      remaining -= batch;
    }

    if (deleteCount === rowsBefore) {
      table.deleteRowsAt(0, 1);
    }
  }

  return {
    status: "OK",
    tableName,
    cutoffPartitionDate,
    rowsBefore,
    rowsDeleted: deleteCount,
    rowsRemaining: table.getRowCount()
  };
}
```

---

## 5. Power Automate Strict Null-Safe `Parse JSON` Schemas (`FL2A` & `FL2B`)

Every nullable sensor value uses `["number", "null"]` so `-9999.0` offline stations (`null`) never fail schema validation in Power Automate.

### Rainfall Result Schema (`parseRainfallHtml.ts` -> `body('Run_script_Rainfall')?['result']`)
```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string" },
    "stateCode": { "type": "string" },
    "ingestRunId": { "type": "string" },
    "rawSnapshotPath": { "type": "string" },
    "dailyDatesIso": { "type": "array", "items": { "type": "string" } },
    "rowsParsed": { "type": "integer" },
    "rowsInserted": { "type": "integer" },
    "rowsDeduplicated": { "type": "integer" },
    "rowsSkippedInvalid": { "type": "integer" },
    "offlineSensorCount": { "type": "integer" },
    "severeAlertCount": { "type": "integer" },
    "diagnosticMessage": { "type": "string" },
    "newRows": { "$ref": "#/definitions/rfRowArray" },
    "severeRainfallAlerts": { "$ref": "#/definitions/rfRowArray" }
  },
  "definitions": {
    "rfRowArray": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "compositeKey": { "type": "string" },
          "stateCode": { "type": "string" },
          "stationId": { "type": "string" },
          "graphStationKey": { "type": "string" },
          "graphStationKeyRaw": { "type": "string" },
          "stationName": { "type": "string" },
          "district": { "type": "string" },
          "readingTimestampIso": { "type": "string" },
          "partitionDate": { "type": "string" },
          "pruneBucketKey": { "type": "string" },
          "dailyDatesCsv": { "type": "string" },
          "rainT6Mm": { "type": ["number", "null"] },
          "rainT5Mm": { "type": ["number", "null"] },
          "rainT4Mm": { "type": ["number", "null"] },
          "rainT3Mm": { "type": ["number", "null"] },
          "rainT2Mm": { "type": ["number", "null"] },
          "rainT1Mm": { "type": ["number", "null"] },
          "rainMidnightMm": { "type": ["number", "null"] },
          "rain1HrMm": { "type": ["number", "null"] },
          "rainfallSeverity": { "type": "string" },
          "isOfflineSensor": { "type": "boolean" },
          "ingestRunId": { "type": "string" },
          "rawSnapshotPath": { "type": "string" }
        },
        "required": ["compositeKey", "stationId", "readingTimestampIso", "pruneBucketKey", "rainfallSeverity", "isOfflineSensor"]
      }
    }
  },
  "required": ["status", "stateCode", "rowsParsed", "rowsInserted", "newRows", "severeRainfallAlerts"]
}
```

### Water Level Result Schema (`parseWaterLevelHtml.ts` -> `body('Run_script_WaterLevel')?['result']`)
```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string" },
    "stateCode": { "type": "string" },
    "ingestRunId": { "type": "string" },
    "rawSnapshotPath": { "type": "string" },
    "rowsParsed": { "type": "integer" },
    "rowsInserted": { "type": "integer" },
    "rowsDeduplicated": { "type": "integer" },
    "rowsSkippedInvalid": { "type": "integer" },
    "offlineSensorCount": { "type": "integer" },
    "thresholdAnomalyCount": { "type": "integer" },
    "dangerCount": { "type": "integer" },
    "warningCount": { "type": "integer" },
    "alertCount": { "type": "integer" },
    "diagnosticMessage": { "type": "string" },
    "newRows": { "$ref": "#/definitions/wlRowArray" },
    "breachedStations": { "$ref": "#/definitions/wlRowArray" }
  },
  "definitions": {
    "wlRowArray": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "compositeKey": { "type": "string" },
          "stateCode": { "type": "string" },
          "stationId": { "type": "string" },
          "graphStationKey": { "type": "string" },
          "graphStationKeyRaw": { "type": "string" },
          "stationName": { "type": "string" },
          "district": { "type": "string" },
          "mainBasin": { "type": "string" },
          "subBasin": { "type": "string" },
          "readingTimestampIso": { "type": "string" },
          "partitionDate": { "type": "string" },
          "pruneBucketKey": { "type": "string" },
          "waterLevelM": { "type": ["number", "null"] },
          "normalM": { "type": ["number", "null"] },
          "alertM": { "type": ["number", "null"] },
          "warningM": { "type": ["number", "null"] },
          "dangerM": { "type": ["number", "null"] },
          "alertStatus": { "type": "string" },
          "distanceToDangerM": { "type": ["number", "null"] },
          "sourceCssStatusId": { "type": "string" },
          "thresholdAnomalyFlag": { "type": "boolean" },
          "isOfflineSensor": { "type": "boolean" },
          "ingestRunId": { "type": "string" },
          "rawSnapshotPath": { "type": "string" }
        },
        "required": ["compositeKey", "stationId", "readingTimestampIso", "pruneBucketKey", "alertStatus", "isOfflineSensor"]
      }
    }
  },
  "required": ["status", "stateCode", "rowsParsed", "rowsInserted", "newRows", "breachedStations"]
}
```
