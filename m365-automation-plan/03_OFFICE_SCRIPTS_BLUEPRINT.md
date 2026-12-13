# Office Scripts Blueprint (Strict TypeScript, Zero `any`, Zero `fetch()`)

**Target Workbook Library:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry/Excel_Staging_Workbooks`  
**Workbooks & Tables (48-Hour Rolling Buffer):**
- `FloodTelemetry_Rainfall_Staging.xlsx` -> Sheet `Rainfall_Staging` -> Table `tblRainfallReadings` (28 columns `0..27`)
- `FloodTelemetry_WaterLevel_Staging.xlsx` -> Sheet `WaterLevel_Staging` -> Table `tblWaterLevelReadings` (29 columns `0..28`)
**Execution Status:** `PROPOSED` (`REQUIRES VALIDATION` in live Excel Online against captured POC payloads; local Node mock harness tests only verify JS parsing logic, not M365 runtime execution).

---

## 1. Non-Negotiable Office Scripts Runtime Guardrails

1. **No External Network Calls:** Power Automate blocks `fetch()` (`fetch is not defined`) and SharePoint-stored scripts cannot reach external URLs. Scripts accept `rawHtml: string` passed from Power Automate `FL2A` / `FL2B`.
2. **5 MB Bridge Payload Protection:** Never call `table.getRangeBetweenHeaderAndTotal().getTexts()` across all 28–29 columns. Always call `table.clearFilters()`, resolve `table.getColumnByName("CompositeKey")` or `table.getColumnByName("IngestDate")` (fallback `PartitionDate`), and read **only that single column** in **15,000-row slices** (`~2.1 MB` max over a 48-hour buffer).
3. **120-Second Timeout & Deletion Safety:**
   - `ExcelScript.Table.addRows(index, values)` returns **`void`**. Never assign its return value. Chunk `addRows` at **250 rows**.
   - Avoid `> 1,000`-row `table.deleteRowsAt` timeouts during pruning: delete bulk expired rows on the dedicated staging sheet via `sheet.getRangeByIndexes(...).getEntireRow().delete(ExcelScript.DeleteShiftDirection.up)` in `5,000`-row chunks, leaving `1` row on full-table expiry followed by a safe 1-row `table.deleteRowsAt(0, 1)` guard.
   - `addRows` accepts `(string | number | boolean)[][]` (not `null`). Map `null` numeric values to `""` when writing Excel cells, while returning `null` in JSON output to Power Automate.
4. **Leading-Zero & Alphanumeric Text Preservation:** Call `range.setNumberFormat("@")` on all text columns **before** calling `table.addRows(-1, chunk)`.
5. **100% Row Accounting & Two-Pass Collision Safety:** Both parsers satisfy:
   - `rowsExtracted === rowsParsed + rowsQuarantined + rowsRejectedMalformed`
   - `rowsParsed === rowsInserted + rowsDeduplicated`

---

## 2. Script 1: `parseRainfallHtml.ts`

```typescript
/**
 * parseRainfallHtml.ts
 * Parses raw PublicInfoBanjir rainfall HTML (searchresultrainfall.php) for one Malaysian state:
 * - Scopes strictly to <table id='normaltable1'>...</table> (excludes scripts/styles/footer DOM)
 * - Uses resilient <td> lookahead boundary surviving orphan </tr>, unclosed <td>, and stray </a>
 * - Validates 13 columns + 6 dynamic rolling daily date headers (T-6..T-1)
 * - Two-pass station identity resolution: separates duplicate SourceStationIDs (1832001, 2027001, 1835001)
 *   via GraphStationKey (including spaces such as "SG MUAR"), flags MissingSourceId_GraphFallback ("No Data"),
 *   and quarantines unresolvable/hard-colliding rows
 * - Separates partial historical -9999.0 failures (e.g., 2430002) from offline sensors (both 1hr & midnight null)
 * - Keeps RainMidnightMm (col 12) and Rain1HrMm (col 13) strictly distinct (never infers 1hr from midnight)
 * - Computes staleness from captureTimestampUtc & reads ONLY CompositeKey column in 15,000-row slices
 *
 * Strictly zero `any` and zero `fetch()`.
 */

type IdentityResolutionStatus =
  | "Resolved"
  | "CollisionDisambiguatedByGraph"
  | "MissingSourceId_GraphFallback"
  | "SourceIdOnly_NoGraphKey"
  | "Unresolved_Quarantined";

type RainfallSeverity =
  | "None"
  | "Light"
  | "Moderate"
  | "Heavy"
  | "VeryHeavy"
  | "Unavailable"
  | "Offline";

type RainfallDataQualityStatus =
  | "Complete"
  | "PartialHistoricalMissing"
  | "CurrentMetricMissing"
  | "Offline";

interface RainfallRowPayload {
  compositeKey: string;
  stationKey: string;
  stateCode: string;
  stationId: string;
  graphStationKey: string;
  graphStationKeyRaw: string;
  identityResolutionStatus: IdentityResolutionStatus;
  stationName: string;
  district: string;
  readingTimestampIso: string;
  partitionDate: string;
  ingestDate: string;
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
  rainfallSeverity: RainfallSeverity;
  dataQualityStatus: RainfallDataQualityStatus;
  hasPartialSensorFailure: boolean;
  historicalValidDaysCount: number;
  isOfflineSensor: boolean;
  isStaleReading: boolean;
  readingAgeMinutes: number;
  ingestRunId: string;
  rawSnapshotPath: string;
}

interface RejectedOrQuarantinedRow {
  rowNumberText: string;
  stationId: string;
  graphStationKeyRaw: string;
  stationName: string;
  district: string;
  readingTimestampRaw: string;
  rejectionReason: string;
}

interface RainfallParseResult {
  status: "OK" | "WAF_BLOCKED" | "UNEXPECTED_HTML" | "SCHEMA_DRIFT" | "EMPTY_TABLE";
  stateCode: string;
  ingestRunId: string;
  rawSnapshotPath: string;
  ingestDate: string;
  dailyDatesIso: string[];
  rowsExtracted: number;
  rowsParsed: number;
  rowsInserted: number;
  rowsDeduplicated: number;
  rowsQuarantined: number;
  rowsRejectedMalformed: number;
  offlineSensorCount: number;
  partialSensorFailureCount: number;
  staleReadingCount: number;
  identityCollisionCount: number;
  missingSourceIdCount: number;
  severeAlertCount: number;
  newRows: RainfallRowPayload[];
  severeRainfallAlerts: RainfallRowPayload[];
  quarantinedRows: RejectedOrQuarantinedRow[];
  rejectedRows: RejectedOrQuarantinedRow[];
  diagnosticMessage: string;
}

interface ParsedCellFragment {
  attr: string;
  innerHtml: string;
}

interface StagedRainfallCandidate {
  rowNumberText: string;
  rawStationId: string;
  isPlaceholderId: boolean;
  graphStationKeyRaw: string;
  graphStationKey: string;
  stationName: string;
  district: string;
  readingTimestampIso: string;
  partitionDate: string;
  pruneBucketKey: string;
  rainT6Mm: number | null;
  rainT5Mm: number | null;
  rainT4Mm: number | null;
  rainT3Mm: number | null;
  rainT2Mm: number | null;
  rainT1Mm: number | null;
  rainMidnightMm: number | null;
  rain1HrMm: number | null;
  historicalValidDaysCount: number;
  hasPartialSensorFailure: boolean;
  isOfflineSensor: boolean;
  dataQualityStatus: RainfallDataQualityStatus;
  rainfallSeverity: RainfallSeverity;
  readingAgeMinutes: number;
  isStaleReading: boolean;
  candidateStationKey: string;
}

type ExcelCellValue = string | number | boolean;

function main(
  workbook: ExcelScript.Workbook,
  rawHtml: string,
  stateCode: string,
  ingestRunId: string,
  rawSnapshotPath: string,
  captureTimestampUtc: string
): RainfallParseResult {
  const normalizedState = stateCode.trim().toUpperCase();
  const captureInfo = parseCaptureUtcContext(captureTimestampUtc);

  const emptyResult: RainfallParseResult = {
    status: "OK",
    stateCode: normalizedState,
    ingestRunId,
    rawSnapshotPath,
    ingestDate: captureInfo.ingestDateMyt,
    dailyDatesIso: [],
    rowsExtracted: 0,
    rowsParsed: 0,
    rowsInserted: 0,
    rowsDeduplicated: 0,
    rowsQuarantined: 0,
    rowsRejectedMalformed: 0,
    offlineSensorCount: 0,
    partialSensorFailureCount: 0,
    staleReadingCount: 0,
    identityCollisionCount: 0,
    missingSourceIdCount: 0,
    severeAlertCount: 0,
    newRows: [],
    severeRainfallAlerts: [],
    quarantinedRows: [],
    rejectedRows: [],
    diagnosticMessage: ""
  };

  if (!rawHtml || rawHtml.trim().length === 0) {
    emptyResult.status = "UNEXPECTED_HTML";
    emptyResult.diagnosticMessage = "Empty HTML payload received.";
    return emptyResult;
  }

  if (isWafBlockedRfHtml(rawHtml)) {
    emptyResult.status = "WAF_BLOCKED";
    emptyResult.diagnosticMessage = "Akamai WAF or interstitial block page detected (missing normaltable1).";
    return emptyResult;
  }

  const scopedTableHtml = isolateNormalTableHtmlRf(rawHtml);
  if (!scopedTableHtml) {
    emptyResult.status = "UNEXPECTED_HTML";
    emptyResult.diagnosticMessage = "Expected table id='normaltable1' not found in rainfall HTML.";
    return emptyResult;
  }

  const dailyDatesIso = extractDailyDatesIsoSafe(scopedTableHtml);
  if (dailyDatesIso.length !== 6) {
    emptyResult.status = "SCHEMA_DRIFT";
    emptyResult.dailyDatesIso = dailyDatesIso;
    emptyResult.diagnosticMessage = `Expected 6 historical daily rainfall headers; found ${dailyDatesIso.length}.`;
    return emptyResult;
  }
  const dailyDatesCsv = dailyDatesIso.join(",");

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

  const rowsExtracted = rowChunks.length - 1;
  const candidates: StagedRainfallCandidate[] = [];
  const rejectedRows: RejectedOrQuarantinedRow[] = [];
  const quarantinedRows: RejectedOrQuarantinedRow[] = [];
  const validSourceIdCounts = new Map<string, number>();

  // Pass 1: Extract and validate every row; count valid SourceStationID occurrences.
  for (let i = 1; i < rowChunks.length; i++) {
    const rawCells = extractTdCellsResilient(rowChunks[i]);
    if (rawCells.length < 13) {
      rejectedRows.push({
        rowNumberText: rawCells.length > 0 ? stripHtmlAndDecode(rawCells[0].innerHtml) : String(i),
        stationId: rawCells.length > 1 ? stripHtmlAndDecode(rawCells[1].innerHtml) : "",
        graphStationKeyRaw: "",
        stationName: rawCells.length > 2 ? stripHtmlAndDecode(rawCells[2].innerHtml) : "",
        district: rawCells.length > 3 ? stripHtmlAndDecode(rawCells[3].innerHtml) : "",
        readingTimestampRaw: rawCells.length > 4 ? stripHtmlAndDecode(rawCells[4].innerHtml) : "",
        rejectionReason: `MALFORMED_ROW: Expected >= 13 cells, found ${rawCells.length}.`
      });
      continue;
    }

    const rowNumberText = stripHtmlAndDecode(rawCells[0].innerHtml);
    const rawStationId = stripHtmlAndDecode(rawCells[1].innerHtml);
    const stationName = stripHtmlAndDecode(rawCells[2].innerHtml);
    const district = stripHtmlAndDecode(rawCells[3].innerHtml);
    const rawTimestamp = stripHtmlAndDecode(rawCells[4].innerHtml);
    const timestampParts = parseMalaysianDateTimeToIso(rawTimestamp);

    if (!timestampParts) {
      rejectedRows.push({
        rowNumberText,
        stationId: rawStationId,
        graphStationKeyRaw: "",
        stationName,
        district,
        readingTimestampRaw: rawTimestamp,
        rejectionReason: "MALFORMED_TIMESTAMP: Could not parse DD/MM/YYYY HH:mm:ss."
      });
      continue;
    }

    const { rawKey: graphStationKeyRaw, normalizedKey: graphStationKey } = extractGraphStationKeyRf(
      rawCells[11].innerHtml
    );

    const isPlaceholderId = isPlaceholderStationIdRf(rawStationId);
    if (!isPlaceholderId) {
      const upperId = rawStationId.toUpperCase();
      validSourceIdCounts.set(upperId, (validSourceIdCounts.get(upperId) || 0) + 1);
    }

    const t6 = parseRainfallMetric(stripHtmlAndDecode(rawCells[5].innerHtml));
    const t5 = parseRainfallMetric(stripHtmlAndDecode(rawCells[6].innerHtml));
    const t4 = parseRainfallMetric(stripHtmlAndDecode(rawCells[7].innerHtml));
    const t3 = parseRainfallMetric(stripHtmlAndDecode(rawCells[8].innerHtml));
    const t2 = parseRainfallMetric(stripHtmlAndDecode(rawCells[9].innerHtml));
    const t1 = parseRainfallMetric(stripHtmlAndDecode(rawCells[10].innerHtml));
    const rainMidnightMm = parseRainfallMetric(stripHtmlAndDecode(rawCells[11].innerHtml));
    const rain1HrMm = parseRainfallMetric(stripHtmlAndDecode(rawCells[12].innerHtml));

    const historicalValues = [t6, t5, t4, t3, t2, t1];
    let historicalValidDaysCount = 0;
    for (let h = 0; h < historicalValues.length; h++) {
      if (historicalValues[h] !== null) {
        historicalValidDaysCount++;
      }
    }

    const isOfflineSensor = rain1HrMm === null && rainMidnightMm === null;
    const hasCurrentMissing = rain1HrMm === null || rainMidnightMm === null;
    const hasPartialSensorFailure =
      !isOfflineSensor && (historicalValidDaysCount < 6 || hasCurrentMissing);

    let dataQualityStatus: RainfallDataQualityStatus = "Complete";
    if (isOfflineSensor) {
      dataQualityStatus = "Offline";
    } else if (rain1HrMm === null || rainMidnightMm === null) {
      dataQualityStatus = "CurrentMetricMissing";
    } else if (historicalValidDaysCount < 6) {
      dataQualityStatus = "PartialHistoricalMissing";
    }

    const rainfallSeverity = classifyRainfallSeverity(rain1HrMm, isOfflineSensor);
    const readingAgeMinutes = Math.round((captureInfo.captureMs - timestampParts.utcMs) / 60000);
    const isStaleReading = readingAgeMinutes > 120;
    const pruneBucketKey = `${normalizedState}_${timestampParts.partitionDate}_B${timestampParts.bucketIndex}`;

    candidates.push({
      rowNumberText,
      rawStationId,
      isPlaceholderId,
      graphStationKeyRaw,
      graphStationKey,
      stationName,
      district,
      readingTimestampIso: timestampParts.isoTimestamp,
      partitionDate: timestampParts.partitionDate,
      pruneBucketKey,
      rainT6Mm: t6,
      rainT5Mm: t5,
      rainT4Mm: t4,
      rainT3Mm: t3,
      rainT2Mm: t2,
      rainT1Mm: t1,
      rainMidnightMm,
      rain1HrMm,
      historicalValidDaysCount,
      hasPartialSensorFailure,
      isOfflineSensor,
      dataQualityStatus,
      rainfallSeverity,
      readingAgeMinutes,
      isStaleReading,
      candidateStationKey: ""
    });
  }

  // Pass 2A: Compute candidate CanonicalStationKey per row and count batch key collisions.
  const candidateKeyCounts = new Map<string, number>();
  for (let i = 0; i < candidates.length; i++) {
    const c = candidates[i];
    const sourceCount = c.isPlaceholderId ? 0 : validSourceIdCounts.get(c.rawStationId.toUpperCase()) || 0;
    if (c.graphStationKey.length > 0) {
      c.candidateStationKey = `RF|${normalizedState}|G:${c.graphStationKey}`;
    } else if (!c.isPlaceholderId && sourceCount === 1) {
      c.candidateStationKey = `RF|${normalizedState}|S:${c.rawStationId.toUpperCase()}`;
    } else {
      c.candidateStationKey = "";
    }

    if (c.candidateStationKey.length > 0) {
      candidateKeyCounts.set(
        c.candidateStationKey,
        (candidateKeyCounts.get(c.candidateStationKey) || 0) + 1
      );
    }
  }

  const existingKeys = loadExistingCompositeKeysColumnOnly(table);
  const seenCompositeKeys = new Set<string>(existingKeys);

  const parsedRows: RainfallRowPayload[] = [];
  const newRows: RainfallRowPayload[] = [];
  const severeAlerts: RainfallRowPayload[] = [];

  let rowsDeduplicated = 0;
  let offlineSensorCount = 0;
  let partialSensorFailureCount = 0;
  let staleReadingCount = 0;
  let identityCollisionCount = 0;
  let missingSourceIdCount = 0;

  // Pass 2B: Finalize identity status, quarantine hard collisions/unresolvables, and deduplicate.
  for (let i = 0; i < candidates.length; i++) {
    const c = candidates[i];
    const keyOccurrence = c.candidateStationKey ? candidateKeyCounts.get(c.candidateStationKey) || 0 : 0;

    if (c.candidateStationKey.length === 0 || keyOccurrence > 1) {
      const reason =
        keyOccurrence > 1
          ? `IDENTITY_HARD_COLLISION: Multiple rows resolved to ${c.candidateStationKey}.`
          : c.isPlaceholderId
          ? "IDENTITY_UNRESOLVED: Missing/placeholder StationID and no GraphStationKey."
          : "IDENTITY_UNRESOLVED: Duplicate SourceStationID without GraphStationKey.";

      quarantinedRows.push({
        rowNumberText: c.rowNumberText,
        stationId: c.rawStationId,
        graphStationKeyRaw: c.graphStationKeyRaw,
        stationName: c.stationName,
        district: c.district,
        readingTimestampRaw: c.readingTimestampIso,
        rejectionReason: reason
      });
      continue;
    }

    const sourceCount = c.isPlaceholderId ? 0 : validSourceIdCounts.get(c.rawStationId.toUpperCase()) || 0;
    let identityResolutionStatus: IdentityResolutionStatus = "Resolved";
    if (c.isPlaceholderId) {
      identityResolutionStatus = "MissingSourceId_GraphFallback";
      missingSourceIdCount++;
    } else if (c.graphStationKey.length === 0) {
      identityResolutionStatus = "SourceIdOnly_NoGraphKey";
    } else if (sourceCount > 1) {
      identityResolutionStatus = "CollisionDisambiguatedByGraph";
      identityCollisionCount++;
    }

    if (c.isOfflineSensor) {
      offlineSensorCount++;
    }
    if (c.hasPartialSensorFailure) {
      partialSensorFailureCount++;
    }
    if (c.isStaleReading) {
      staleReadingCount++;
    }

    const compositeKey = `${c.candidateStationKey}|${c.readingTimestampIso}`;
    const record: RainfallRowPayload = {
      compositeKey,
      stationKey: c.candidateStationKey,
      stateCode: normalizedState,
      stationId: c.rawStationId,
      graphStationKey: c.graphStationKey,
      graphStationKeyRaw: c.graphStationKeyRaw,
      identityResolutionStatus,
      stationName: c.stationName,
      district: c.district,
      readingTimestampIso: c.readingTimestampIso,
      partitionDate: c.partitionDate,
      ingestDate: captureInfo.ingestDateMyt,
      pruneBucketKey: c.pruneBucketKey,
      dailyDatesCsv,
      rainT6Mm: c.rainT6Mm,
      rainT5Mm: c.rainT5Mm,
      rainT4Mm: c.rainT4Mm,
      rainT3Mm: c.rainT3Mm,
      rainT2Mm: c.rainT2Mm,
      rainT1Mm: c.rainT1Mm,
      rainMidnightMm: c.rainMidnightMm,
      rain1HrMm: c.rain1HrMm,
      rainfallSeverity: c.rainfallSeverity,
      dataQualityStatus: c.dataQualityStatus,
      hasPartialSensorFailure: c.hasPartialSensorFailure,
      historicalValidDaysCount: c.historicalValidDaysCount,
      isOfflineSensor: c.isOfflineSensor,
      isStaleReading: c.isStaleReading,
      readingAgeMinutes: c.readingAgeMinutes,
      ingestRunId,
      rawSnapshotPath
    };

    parsedRows.push(record);

    if (seenCompositeKeys.has(compositeKey)) {
      rowsDeduplicated++;
      continue;
    }

    seenCompositeKeys.add(compositeKey);
    newRows.push(record);

    // Exclude fallback/quarantined identities from automated branch-impact alerting.
    if (
      record.rain1HrMm !== null &&
      record.rain1HrMm >= 30 &&
      record.identityResolutionStatus !== "MissingSourceId_GraphFallback" &&
      record.identityResolutionStatus !== "Unresolved_Quarantined"
    ) {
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
    ingestDate: captureInfo.ingestDateMyt,
    dailyDatesIso,
    rowsExtracted,
    rowsParsed: parsedRows.length,
    rowsInserted: newRows.length,
    rowsDeduplicated,
    rowsQuarantined: quarantinedRows.length,
    rowsRejectedMalformed: rejectedRows.length,
    offlineSensorCount,
    partialSensorFailureCount,
    staleReadingCount,
    identityCollisionCount,
    missingSourceIdCount,
    severeAlertCount: severeAlerts.length,
    newRows,
    severeRainfallAlerts: severeAlerts,
    quarantinedRows,
    rejectedRows,
    diagnosticMessage: `Extracted=${rowsExtracted}; Parsed=${parsedRows.length}; Inserted=${newRows.length}; Dedup=${rowsDeduplicated}; Quarantined=${quarantinedRows.length}; Rejected=${rejectedRows.length}.`
  };
}

function isWafBlockedRfHtml(html: string): boolean {
  if (/id=['"]?normaltable1['"]?/i.test(html)) {
    return false;
  }
  return (
    /<title>\s*Access Denied\s*<\/title>/i.test(html) ||
    /Reference\s*#[0-9a-f.]+/i.test(html) ||
    /_abck|edgesuite\.net|akamai|just a moment/i.test(html)
  );
}

function isolateNormalTableHtmlRf(rawHtml: string): string | null {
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

function isPlaceholderStationIdRf(stationId: string): boolean {
  const trimmed = stationId.trim().toLowerCase();
  return trimmed.length === 0 || trimmed === "no data" || trimmed === "-" || trimmed === "n/a" || trimmed === "null";
}

function extractGraphStationKeyRf(cellHtml: string): { rawKey: string; normalizedKey: string } {
  // Allows spaces inside stationid= param (e.g., stationid=SG MUAR) up to quote or &.
  const hrefMatch = cellHtml.match(/stationid=([^&'">]+)/i);
  if (!hrefMatch || !hrefMatch[1]) {
    return { rawKey: "", normalizedKey: "" };
  }
  let rawKey = hrefMatch[1];
  try {
    rawKey = decodeURIComponent(rawKey);
  } catch {
    // Retain raw token if malformed percent-encoding.
  }
  rawKey = rawKey.trim();
  const normalizedKey = rawKey.replace(/_+$/, "").replace(/\s+/g, "_").toUpperCase();
  return { rawKey, normalizedKey };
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

function parseCaptureUtcContext(captureTimestampUtc: string): { captureMs: number; ingestDateMyt: string } {
  const parsed = Date.parse(captureTimestampUtc);
  const captureMs = Number.isFinite(parsed) ? parsed : Date.now();
  const mytDate = new Date(captureMs + 8 * 3600 * 1000);
  const yyyy = mytDate.getUTCFullYear();
  const mm = String(mytDate.getUTCMonth() + 1).padStart(2, "0");
  const dd = String(mytDate.getUTCDate()).padStart(2, "0");
  return { captureMs, ingestDateMyt: `${yyyy}-${mm}-${dd}` };
}

function parseMalaysianDateTimeToIso(
  raw: string
): { isoTimestamp: string; partitionDate: string; bucketIndex: number; utcMs: number } | null {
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
  const isoTimestamp = `${partitionDate}T${hour}:${minute}:${second}+08:00`;
  const utcMs = Date.parse(isoTimestamp);
  if (!Number.isFinite(utcMs)) {
    return null;
  }
  const hourNum = Number(hour);
  const bucketIndex = Number.isFinite(hourNum) ? Math.min(5, Math.max(0, Math.floor(hourNum / 4))) : 0;
  return { isoTimestamp, partitionDate, bucketIndex, utcMs };
}

function classifyRainfallSeverity(
  rain1HrMm: number | null,
  isOfflineSensor: boolean
): RainfallSeverity {
  if (isOfflineSensor) {
    return "Offline";
  }
  if (rain1HrMm === null) {
    return "Unavailable";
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
  // Exact 0-based text & numeric indices matching tblRainfallReadings (28 cols: 0..27)
  const textColumns = [0, 1, 2, 3, 4, 5, 8, 9, 10, 11, 25, 26, 27];
  const numericColumns = [12, 13, 14, 15, 16, 17, 18, 19];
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
        item.stationKey,
        item.stateCode,
        item.stationId,
        item.graphStationKey,
        item.identityResolutionStatus,
        item.stationName,
        item.district,
        item.readingTimestampIso,
        item.partitionDate,
        item.ingestDate,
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
        item.dataQualityStatus,
        item.hasPartialSensorFailure,
        item.isOfflineSensor,
        item.isStaleReading,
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
 * - Scopes strictly to <table id='normaltable1'>...</table> (excludes modal/scripts/footer DOM)
 * - Bypasses orphan </tr> tags via <tr class='item'> splitting and lookahead <td> boundary
 * - Two-pass station identity resolution: separates duplicate SourceStationIDs via GraphStationKey,
 *   flags MissingSourceId_GraphFallback ("No Data" or empty ""), and quarantines unresolvable collisions
 * - Preserves negative water levels (e.g., -1.27 m) and legitimate 0.00 Normal / Alert thresholds (1436401)
 * - Distinguishes MissingThresholds (-), AllZeroUnconfigured (0.00/0.00/0.00), NormalOutOfOrder (2626401),
 *   and CriticalNonMonotonic (0460031WL -> ThresholdUncertain in breach band, excluded from auto-alerts)
 * - Extracts SourceCssStatusId from <td data-th='wl' id='...'> first, falling back to <a id='...'>
 * - Reads ONLY CompositeKey column via getColumnByName() in 15,000-row slices
 *
 * Strictly zero `any` and zero `fetch()`.
 */

type WaterLevelIdentityStatus =
  | "Resolved"
  | "CollisionDisambiguatedByGraph"
  | "MissingSourceId_GraphFallback"
  | "SourceIdOnly_NoGraphKey"
  | "Unresolved_Quarantined";

type WaterLevelStatus =
  | "Danger"
  | "Warning"
  | "Alert"
  | "Normal"
  | "ThresholdUncertain"
  | "NoThreshold"
  | "Offline";

type ThresholdAnomalyType =
  | "None"
  | "MissingThresholds"
  | "AllZeroUnconfigured"
  | "NormalOutOfOrder"
  | "CriticalNonMonotonic";

type ThresholdValidationStatus =
  | "Valid"
  | "ValidWithNormalAnomaly"
  | "UncertainCriticalOrder"
  | "Unavailable";

interface WaterLevelRowPayload {
  compositeKey: string;
  stationKey: string;
  stateCode: string;
  stationId: string;
  graphStationKey: string;
  graphStationKeyRaw: string;
  identityResolutionStatus: WaterLevelIdentityStatus;
  stationName: string;
  district: string;
  mainBasin: string;
  subBasin: string;
  readingTimestampIso: string;
  partitionDate: string;
  ingestDate: string;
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
  thresholdAnomalyType: ThresholdAnomalyType;
  thresholdValidationStatus: ThresholdValidationStatus;
  isOfflineSensor: boolean;
  isStaleReading: boolean;
  readingAgeMinutes: number;
  ingestRunId: string;
  rawSnapshotPath: string;
}

interface WlRejectedOrQuarantinedRow {
  rowNumberText: string;
  stationId: string;
  graphStationKeyRaw: string;
  stationName: string;
  district: string;
  readingTimestampRaw: string;
  rejectionReason: string;
}

interface WaterLevelParseResult {
  status: "OK" | "WAF_BLOCKED" | "UNEXPECTED_HTML" | "SCHEMA_DRIFT" | "EMPTY_TABLE";
  stateCode: string;
  ingestRunId: string;
  rawSnapshotPath: string;
  ingestDate: string;
  rowsExtracted: number;
  rowsParsed: number;
  rowsInserted: number;
  rowsDeduplicated: number;
  rowsQuarantined: number;
  rowsRejectedMalformed: number;
  offlineSensorCount: number;
  thresholdAnomalyCount: number;
  staleReadingCount: number;
  identityCollisionCount: number;
  missingSourceIdCount: number;
  dangerCount: number;
  warningCount: number;
  alertCount: number;
  newRows: WaterLevelRowPayload[];
  breachedStations: WaterLevelRowPayload[];
  quarantinedRows: WlRejectedOrQuarantinedRow[];
  rejectedRows: WlRejectedOrQuarantinedRow[];
  diagnosticMessage: string;
}

interface ParsedTdCell {
  dataTh: string;
  tdId: string;
  innerHtml: string;
  text: string;
}

interface StagedWlCandidate {
  rowNumberText: string;
  rawStationId: string;
  isPlaceholderId: boolean;
  graphStationKeyRaw: string;
  graphStationKey: string;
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
  thresholdAnomalyType: ThresholdAnomalyType;
  thresholdValidationStatus: ThresholdValidationStatus;
  isOfflineSensor: boolean;
  isStaleReading: boolean;
  readingAgeMinutes: number;
  candidateStationKey: string;
}

type ExcelCellValue = string | number | boolean;

function main(
  workbook: ExcelScript.Workbook,
  rawHtml: string,
  stateCode: string,
  ingestRunId: string,
  rawSnapshotPath: string,
  captureTimestampUtc: string
): WaterLevelParseResult {
  const normalizedState = stateCode.trim().toUpperCase();
  const captureInfo = parseWlCaptureUtcContext(captureTimestampUtc);

  const emptyResult: WaterLevelParseResult = {
    status: "OK",
    stateCode: normalizedState,
    ingestRunId,
    rawSnapshotPath,
    ingestDate: captureInfo.ingestDateMyt,
    rowsExtracted: 0,
    rowsParsed: 0,
    rowsInserted: 0,
    rowsDeduplicated: 0,
    rowsQuarantined: 0,
    rowsRejectedMalformed: 0,
    offlineSensorCount: 0,
    thresholdAnomalyCount: 0,
    staleReadingCount: 0,
    identityCollisionCount: 0,
    missingSourceIdCount: 0,
    dangerCount: 0,
    warningCount: 0,
    alertCount: 0,
    newRows: [],
    breachedStations: [],
    quarantinedRows: [],
    rejectedRows: [],
    diagnosticMessage: ""
  };

  if (!rawHtml || rawHtml.trim().length === 0) {
    emptyResult.status = "UNEXPECTED_HTML";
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
    emptyResult.status = "UNEXPECTED_HTML";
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

  const rowsExtracted = rowChunks.length - 1;
  const candidates: StagedWlCandidate[] = [];
  const rejectedRows: WlRejectedOrQuarantinedRow[] = [];
  const quarantinedRows: WlRejectedOrQuarantinedRow[] = [];
  const validSourceIdCounts = new Map<string, number>();

  // Pass 1: Extract cells, validate timestamps & thresholds, count valid SourceStationIDs.
  for (let i = 1; i < rowChunks.length; i++) {
    const cells = extractWaterLevelCellsResilient(rowChunks[i]);
    if (cells.length < 12) {
      rejectedRows.push({
        rowNumberText: cells.length > 0 ? cells[0].text : String(i),
        stationId: cells.length > 1 ? cells[1].text : "",
        graphStationKeyRaw: "",
        stationName: cells.length > 2 ? cells[2].text : "",
        district: cells.length > 3 ? cells[3].text : "",
        readingTimestampRaw: cells.length > 6 ? cells[6].text : "",
        rejectionReason: `MALFORMED_ROW: Expected >= 12 cells, found ${cells.length}.`
      });
      continue;
    }

    const byDataTh = new Map<string, ParsedTdCell>();
    for (let c = 0; c < cells.length; c++) {
      if (cells[c].dataTh.length > 0) {
        byDataTh.set(cells[c].dataTh, cells[c]);
      }
    }

    const noCell = getCellByDataThOrIndex(byDataTh, cells, ["no"], 0);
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

    const rawStationId = stationIdCell.text;
    const timestampParts = parseWlDateTimeToIso(lastUpdateCell.text);

    if (!timestampParts) {
      rejectedRows.push({
        rowNumberText: noCell.text,
        stationId: rawStationId,
        graphStationKeyRaw: "",
        stationName: stationNameCell.text,
        district: districtCell.text,
        readingTimestampRaw: lastUpdateCell.text,
        rejectionReason: "MALFORMED_TIMESTAMP: Could not parse DD/MM/YYYY HH:mm."
      });
      continue;
    }

    const { rawKey: graphStationKeyRaw, normalizedKey: graphStationKey } = extractWlGraphKey(
      wlCell.innerHtml
    );

    const isPlaceholderId = isPlaceholderStationIdWl(rawStationId);
    if (!isPlaceholderId) {
      const upperId = rawStationId.toUpperCase();
      validSourceIdCounts.set(upperId, (validSourceIdCounts.get(upperId) || 0) + 1);
    }

    const waterLevelM = parseNullableFloat(wlCell.text, false);
    const normalM = parseNullableFloat(normalCell.text, true);
    const alertM = parseNullableFloat(alertCell.text, true);
    const warningM = parseNullableFloat(warningCell.text, true);
    const dangerM = parseNullableFloat(dangerCell.text, true);

    const anchorCssId = extractAnchorCssId(wlCell.innerHtml);
    const sourceCssStatusId = wlCell.tdId.length > 0 ? wlCell.tdId : anchorCssId;

    const evalResult = evaluateWaterLevelThresholds(
      waterLevelM,
      normalM,
      alertM,
      warningM,
      dangerM
    );

    const distanceToDangerM =
      waterLevelM !== null &&
      dangerM !== null &&
      (evalResult.thresholdValidationStatus === "Valid" ||
        evalResult.thresholdValidationStatus === "ValidWithNormalAnomaly")
        ? Math.round((dangerM - waterLevelM) * 100) / 100
        : null;

    const readingAgeMinutes = Math.round((captureInfo.captureMs - timestampParts.utcMs) / 60000);
    const isStaleReading = readingAgeMinutes > 120;
    const pruneBucketKey = `${normalizedState}_${timestampParts.partitionDate}_B${timestampParts.bucketIndex}`;

    candidates.push({
      rowNumberText: noCell.text,
      rawStationId,
      isPlaceholderId,
      graphStationKeyRaw,
      graphStationKey,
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
      alertStatus: evalResult.alertStatus,
      distanceToDangerM,
      sourceCssStatusId,
      thresholdAnomalyFlag: evalResult.thresholdAnomalyFlag,
      thresholdAnomalyType: evalResult.thresholdAnomalyType,
      thresholdValidationStatus: evalResult.thresholdValidationStatus,
      isOfflineSensor: evalResult.alertStatus === "Offline",
      isStaleReading,
      readingAgeMinutes,
      candidateStationKey: ""
    });
  }

  // Pass 2A: Compute candidate CanonicalStationKey per row and detect collisions.
  const candidateKeyCounts = new Map<string, number>();
  for (let i = 0; i < candidates.length; i++) {
    const c = candidates[i];
    const sourceCount = c.isPlaceholderId ? 0 : validSourceIdCounts.get(c.rawStationId.toUpperCase()) || 0;
    if (c.graphStationKey.length > 0) {
      c.candidateStationKey = `WL|${normalizedState}|G:${c.graphStationKey}`;
    } else if (!c.isPlaceholderId && sourceCount === 1) {
      c.candidateStationKey = `WL|${normalizedState}|S:${c.rawStationId.toUpperCase()}`;
    } else {
      c.candidateStationKey = "";
    }

    if (c.candidateStationKey.length > 0) {
      candidateKeyCounts.set(
        c.candidateStationKey,
        (candidateKeyCounts.get(c.candidateStationKey) || 0) + 1
      );
    }
  }

  const existingKeys = loadExistingCompositeKeysColumnOnlyWl(table);
  const seenCompositeKeys = new Set<string>(existingKeys);

  const parsedRows: WaterLevelRowPayload[] = [];
  const newRows: WaterLevelRowPayload[] = [];
  const breachedStations: WaterLevelRowPayload[] = [];

  let rowsDeduplicated = 0;
  let offlineSensorCount = 0;
  let thresholdAnomalyCount = 0;
  let staleReadingCount = 0;
  let identityCollisionCount = 0;
  let missingSourceIdCount = 0;
  let dangerCount = 0;
  let warningCount = 0;
  let alertCount = 0;

  // Pass 2B: Finalize identity status, quarantine hard collisions/unresolvables, and deduplicate.
  for (let i = 0; i < candidates.length; i++) {
    const c = candidates[i];
    const keyOccurrence = c.candidateStationKey ? candidateKeyCounts.get(c.candidateStationKey) || 0 : 0;

    if (c.candidateStationKey.length === 0 || keyOccurrence > 1) {
      const reason =
        keyOccurrence > 1
          ? `IDENTITY_HARD_COLLISION: Multiple rows resolved to ${c.candidateStationKey}.`
          : c.isPlaceholderId
          ? "IDENTITY_UNRESOLVED: Missing/placeholder StationID and no GraphStationKey."
          : "IDENTITY_UNRESOLVED: Duplicate SourceStationID without GraphStationKey.";

      quarantinedRows.push({
        rowNumberText: c.rowNumberText,
        stationId: c.rawStationId,
        graphStationKeyRaw: c.graphStationKeyRaw,
        stationName: c.stationName,
        district: c.district,
        readingTimestampRaw: c.readingTimestampIso,
        rejectionReason: reason
      });
      continue;
    }

    const sourceCount = c.isPlaceholderId ? 0 : validSourceIdCounts.get(c.rawStationId.toUpperCase()) || 0;
    let identityResolutionStatus: WaterLevelIdentityStatus = "Resolved";
    if (c.isPlaceholderId) {
      identityResolutionStatus = "MissingSourceId_GraphFallback";
      missingSourceIdCount++;
    } else if (c.graphStationKey.length === 0) {
      identityResolutionStatus = "SourceIdOnly_NoGraphKey";
    } else if (sourceCount > 1) {
      identityResolutionStatus = "CollisionDisambiguatedByGraph";
      identityCollisionCount++;
    }

    if (c.thresholdAnomalyFlag) {
      thresholdAnomalyCount++;
    }
    if (c.isStaleReading) {
      staleReadingCount++;
    }
    if (c.isOfflineSensor) {
      offlineSensorCount++;
    } else if (c.alertStatus === "Danger") {
      dangerCount++;
    } else if (c.alertStatus === "Warning") {
      warningCount++;
    } else if (c.alertStatus === "Alert") {
      alertCount++;
    }

    const compositeKey = `${c.candidateStationKey}|${c.readingTimestampIso}`;
    const record: WaterLevelRowPayload = {
      compositeKey,
      stationKey: c.candidateStationKey,
      stateCode: normalizedState,
      stationId: c.rawStationId,
      graphStationKey: c.graphStationKey,
      graphStationKeyRaw: c.graphStationKeyRaw,
      identityResolutionStatus,
      stationName: c.stationName,
      district: c.district,
      mainBasin: c.mainBasin,
      subBasin: c.subBasin,
      readingTimestampIso: c.readingTimestampIso,
      partitionDate: c.partitionDate,
      ingestDate: captureInfo.ingestDateMyt,
      pruneBucketKey: c.pruneBucketKey,
      waterLevelM: c.waterLevelM,
      normalM: c.normalM,
      alertM: c.alertM,
      warningM: c.warningM,
      dangerM: c.dangerM,
      alertStatus: c.alertStatus,
      distanceToDangerM: c.distanceToDangerM,
      sourceCssStatusId: c.sourceCssStatusId,
      thresholdAnomalyFlag: c.thresholdAnomalyFlag,
      thresholdAnomalyType: c.thresholdAnomalyType,
      thresholdValidationStatus: c.thresholdValidationStatus,
      isOfflineSensor: c.isOfflineSensor,
      isStaleReading: c.isStaleReading,
      readingAgeMinutes: c.readingAgeMinutes,
      ingestRunId,
      rawSnapshotPath
    };

    parsedRows.push(record);

    if (seenCompositeKeys.has(compositeKey)) {
      rowsDeduplicated++;
      continue;
    }

    seenCompositeKeys.add(compositeKey);
    newRows.push(record);

    // Exclude fallback/quarantined identities and uncertain/unconfigured thresholds from automated alerting.
    if (
      (record.alertStatus === "Danger" || record.alertStatus === "Warning") &&
      record.identityResolutionStatus !== "MissingSourceId_GraphFallback" &&
      record.identityResolutionStatus !== "Unresolved_Quarantined"
    ) {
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
    ingestDate: captureInfo.ingestDateMyt,
    rowsExtracted,
    rowsParsed: parsedRows.length,
    rowsInserted: newRows.length,
    rowsDeduplicated,
    rowsQuarantined: quarantinedRows.length,
    rowsRejectedMalformed: rejectedRows.length,
    offlineSensorCount,
    thresholdAnomalyCount,
    staleReadingCount,
    identityCollisionCount,
    missingSourceIdCount,
    dangerCount,
    warningCount,
    alertCount,
    newRows,
    breachedStations,
    quarantinedRows,
    rejectedRows,
    diagnosticMessage: `Extracted=${rowsExtracted}; Parsed=${parsedRows.length}; Inserted=${newRows.length}; Danger=${dangerCount}; Warning=${warningCount}; Quarantined=${quarantinedRows.length}; Rejected=${rejectedRows.length}.`
  };
}

function isWafBlockedWaterHtml(html: string): boolean {
  if (/id=['"]?normaltable1['"]?/i.test(html)) {
    return false;
  }
  return (
    /<title>\s*Access Denied\s*<\/title>/i.test(html) ||
    /Reference\s*#[0-9a-f.]+/i.test(html) ||
    /_abck|edgesuite\.net|akamai|just a moment/i.test(html)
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
    const tdIdMatch = attrText.match(/\bid=['"]([^'"]*)['"]/i);
    const dataTh = dataThMatch && dataThMatch[1] ? dataThMatch[1].trim().toLowerCase() : "";
    const tdId = tdIdMatch && tdIdMatch[1] ? tdIdMatch[1].trim() : "";
    cells.push({
      dataTh,
      tdId,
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

function isPlaceholderStationIdWl(stationId: string): boolean {
  const trimmed = stationId.trim().toLowerCase();
  return trimmed.length === 0 || trimmed === "no data" || trimmed === "-" || trimmed === "n/a" || trimmed === "null";
}

function extractWlGraphKey(cellHtml: string): { rawKey: string; normalizedKey: string } {
  const hrefMatch = cellHtml.match(/stationid=([^&'">]+)/i);
  if (!hrefMatch || !hrefMatch[1]) {
    return { rawKey: "", normalizedKey: "" };
  }
  let rawKey = hrefMatch[1];
  try {
    rawKey = decodeURIComponent(rawKey);
  } catch {
    // Retain raw token if malformed percent-encoding.
  }
  rawKey = rawKey.trim();
  const normalizedKey = rawKey.replace(/_+$/, "").replace(/\s+/g, "_").toUpperCase();
  return { rawKey, normalizedKey };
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

function evaluateWaterLevelThresholds(
  waterLevelM: number | null,
  normalM: number | null,
  alertM: number | null,
  warningM: number | null,
  dangerM: number | null
): {
  alertStatus: WaterLevelStatus;
  thresholdAnomalyFlag: boolean;
  thresholdAnomalyType: ThresholdAnomalyType;
  thresholdValidationStatus: ThresholdValidationStatus;
} {
  // 1. All thresholds absent ('-')
  if (normalM === null && alertM === null && warningM === null && dangerM === null) {
    return {
      alertStatus: waterLevelM === null ? "Offline" : "NoThreshold",
      thresholdAnomalyFlag: true,
      thresholdAnomalyType: "MissingThresholds",
      thresholdValidationStatus: "Unavailable"
    };
  }

  // 2. All critical thresholds explicitly 0.00 (unconfigured placeholder)
  if (alertM === 0 && warningM === 0 && dangerM === 0) {
    return {
      alertStatus: waterLevelM === null ? "Offline" : "NoThreshold",
      thresholdAnomalyFlag: true,
      thresholdAnomalyType: "AllZeroUnconfigured",
      thresholdValidationStatus: "Unavailable"
    };
  }

  // 3. Partial missing critical threshold(s)
  if (alertM === null || warningM === null || dangerM === null) {
    return {
      alertStatus: waterLevelM === null ? "Offline" : "ThresholdUncertain",
      thresholdAnomalyFlag: true,
      thresholdAnomalyType: "MissingThresholds",
      thresholdValidationStatus: "Unavailable"
    };
  }

  // 4. Critical tiers present (zero allowed on individual tiers such as Alert=0.00 on 1436401)
  if (!(alertM < warningM && warningM < dangerM)) {
    const minCritical = Math.min(alertM, warningM, dangerM);
    let status: WaterLevelStatus = "ThresholdUncertain";
    if (waterLevelM === null) {
      status = "Offline";
    } else if (waterLevelM < minCritical) {
      status = "Normal";
    }
    return {
      alertStatus: status,
      thresholdAnomalyFlag: true,
      thresholdAnomalyType: "CriticalNonMonotonic",
      thresholdValidationStatus: "UncertainCriticalOrder"
    };
  }

  // 5. Critical tiers strictly monotonic (alertM < warningM < dangerM)
  const normalOutOfOrder = normalM !== null && normalM >= alertM;
  let alertStatus: WaterLevelStatus = "Normal";
  if (waterLevelM === null) {
    alertStatus = "Offline";
  } else if (waterLevelM >= dangerM) {
    alertStatus = "Danger";
  } else if (waterLevelM >= warningM) {
    alertStatus = "Warning";
  } else if (waterLevelM >= alertM) {
    alertStatus = "Alert";
  }

  return {
    alertStatus,
    thresholdAnomalyFlag: normalOutOfOrder,
    thresholdAnomalyType: normalOutOfOrder ? "NormalOutOfOrder" : "None",
    thresholdValidationStatus: normalOutOfOrder ? "ValidWithNormalAnomaly" : "Valid"
  };
}

function parseWlCaptureUtcContext(captureTimestampUtc: string): { captureMs: number; ingestDateMyt: string } {
  const parsed = Date.parse(captureTimestampUtc);
  const captureMs = Number.isFinite(parsed) ? parsed : Date.now();
  const mytDate = new Date(captureMs + 8 * 3600 * 1000);
  const yyyy = mytDate.getUTCFullYear();
  const mm = String(mytDate.getUTCMonth() + 1).padStart(2, "0");
  const dd = String(mytDate.getUTCDate()).padStart(2, "0");
  return { captureMs, ingestDateMyt: `${yyyy}-${mm}-${dd}` };
}

function parseWlDateTimeToIso(
  raw: string
): { isoTimestamp: string; partitionDate: string; bucketIndex: number; utcMs: number } | null {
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
  const isoTimestamp = `${partitionDate}T${hour}:${minute}:${second}+08:00`;
  const utcMs = Date.parse(isoTimestamp);
  if (!Number.isFinite(utcMs)) {
    return null;
  }
  const hourNum = Number(hour);
  const bucketIndex = Number.isFinite(hourNum) ? Math.min(5, Math.max(0, Math.floor(hourNum / 4))) : 0;
  return { isoTimestamp, partitionDate, bucketIndex, utcMs };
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
  // Exact 0-based text & numeric indices matching tblWaterLevelReadings (29 cols: 0..28)
  const textColumns = [0, 1, 2, 3, 4, 5, 10, 11, 12, 20, 22, 23, 26, 27, 28];
  const numericColumns = [13, 14, 15, 16, 17, 19];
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
        item.stationKey,
        item.stateCode,
        item.stationId,
        item.graphStationKey,
        item.identityResolutionStatus,
        item.stationName,
        item.district,
        item.mainBasin,
        item.subBasin,
        item.readingTimestampIso,
        item.partitionDate,
        item.ingestDate,
        toExcelWlNumericCell(item.waterLevelM),
        toExcelWlNumericCell(item.normalM),
        toExcelWlNumericCell(item.alertM),
        toExcelWlNumericCell(item.warningM),
        toExcelWlNumericCell(item.dangerM),
        item.alertStatus,
        toExcelWlNumericCell(item.distanceToDangerM),
        item.sourceCssStatusId,
        item.thresholdAnomalyFlag,
        item.thresholdAnomalyType,
        item.thresholdValidationStatus,
        item.isOfflineSensor,
        item.isStaleReading,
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
 * - Resolves monotonic IngestDate via table.getColumnByName("IngestDate") (fallback PartitionDate)
 *   so stale station timestamps (e.g., 21h+ old sensors) never block top-row pruning
 * - Reads only that single column in 15,000-row slices
 * - Deletes contiguous expired top rows via dedicated-sheet getEntireRow().delete(up) in 5,000-row chunks,
 *   plus a 1-row table.deleteRowsAt(0, 1) guard when 100% of rows expire
 *
 * Strictly zero `any` and zero `fetch()`.
 */

interface PruneResult {
  status: "OK" | "TABLE_NOT_FOUND" | "COLUMN_NOT_FOUND";
  tableName: string;
  dateColumnUsed: string;
  cutoffDate: string;
  rowsBefore: number;
  rowsDeleted: number;
  rowsRemaining: number;
}

function main(
  workbook: ExcelScript.Workbook,
  tableName: string,
  cutoffDate: string
): PruneResult {
  const table = workbook.getTable(tableName);
  if (!table) {
    return {
      status: "TABLE_NOT_FOUND",
      tableName,
      dateColumnUsed: "",
      cutoffDate,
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
      dateColumnUsed: "IngestDate",
      cutoffDate,
      rowsBefore: 0,
      rowsDeleted: 0,
      rowsRemaining: 0
    };
  }

  let dateCol = table.getColumnByName("IngestDate");
  let dateColumnUsed = "IngestDate";
  if (!dateCol) {
    dateCol = table.getColumnByName("PartitionDate");
    dateColumnUsed = "PartitionDate";
  }
  if (!dateCol) {
    return {
      status: "COLUMN_NOT_FOUND",
      tableName,
      dateColumnUsed: "",
      cutoffDate,
      rowsBefore,
      rowsDeleted: 0,
      rowsRemaining: rowsBefore
    };
  }

  const sheet = table.getWorksheet();
  const dateColRange = dateCol.getRangeBetweenHeaderAndTotal();
  const firstDataRow = dateColRange.getRowIndex();
  const dateColIdx = dateColRange.getColumnIndex();
  const sliceSize = 15000;

  let deleteCount = 0;
  let reachedActiveWindow = false;

  for (let offset = 0; offset < rowsBefore && !reachedActiveWindow; offset += sliceSize) {
    const count = Math.min(sliceSize, rowsBefore - offset);
    const dateTexts = sheet.getRangeByIndexes(firstDataRow + offset, dateColIdx, count, 1).getTexts();
    for (let i = 0; i < dateTexts.length; i++) {
      const d = dateTexts[i][0] ? dateTexts[i][0].trim() : "";
      if (/^\d{4}-\d{2}-\d{2}$/.test(d) && d < cutoffDate) {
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
    dateColumnUsed,
    cutoffDate,
    rowsBefore,
    rowsDeleted: deleteCount,
    rowsRemaining: table.getRowCount()
  };
}
```

---

## 5. Power Automate Strict Null-Safe `Parse JSON` Schemas (`FL2A` & `FL2B`)

Every nullable sensor value uses `["number", "null"]` so `-9999.0` offline or partial-failure metrics (`null`) never fail schema validation in Power Automate.

### Rainfall Result Schema (`parseRainfallHtml.ts` -> `body('Run_script_Rainfall')?['result']`)
```json
{
  "type": "object",
  "properties": {
    "status": { "type": "string" },
    "stateCode": { "type": "string" },
    "ingestRunId": { "type": "string" },
    "rawSnapshotPath": { "type": "string" },
    "ingestDate": { "type": "string" },
    "dailyDatesIso": { "type": "array", "items": { "type": "string" } },
    "rowsExtracted": { "type": "integer" },
    "rowsParsed": { "type": "integer" },
    "rowsInserted": { "type": "integer" },
    "rowsDeduplicated": { "type": "integer" },
    "rowsQuarantined": { "type": "integer" },
    "rowsRejectedMalformed": { "type": "integer" },
    "offlineSensorCount": { "type": "integer" },
    "partialSensorFailureCount": { "type": "integer" },
    "staleReadingCount": { "type": "integer" },
    "identityCollisionCount": { "type": "integer" },
    "missingSourceIdCount": { "type": "integer" },
    "severeAlertCount": { "type": "integer" },
    "diagnosticMessage": { "type": "string" },
    "newRows": { "$ref": "#/definitions/rfRowArray" },
    "severeRainfallAlerts": { "$ref": "#/definitions/rfRowArray" },
    "quarantinedRows": { "$ref": "#/definitions/rfRejectedArray" },
    "rejectedRows": { "$ref": "#/definitions/rfRejectedArray" }
  },
  "definitions": {
    "rfRowArray": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "compositeKey": { "type": "string" },
          "stationKey": { "type": "string" },
          "stateCode": { "type": "string" },
          "stationId": { "type": "string" },
          "graphStationKey": { "type": "string" },
          "graphStationKeyRaw": { "type": "string" },
          "identityResolutionStatus": { "type": "string" },
          "stationName": { "type": "string" },
          "district": { "type": "string" },
          "readingTimestampIso": { "type": "string" },
          "partitionDate": { "type": "string" },
          "ingestDate": { "type": "string" },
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
          "dataQualityStatus": { "type": "string" },
          "hasPartialSensorFailure": { "type": "boolean" },
          "historicalValidDaysCount": { "type": "integer" },
          "isOfflineSensor": { "type": "boolean" },
          "isStaleReading": { "type": "boolean" },
          "readingAgeMinutes": { "type": "integer" },
          "ingestRunId": { "type": "string" },
          "rawSnapshotPath": { "type": "string" }
        },
        "required": [
          "compositeKey",
          "stationKey",
          "stationId",
          "identityResolutionStatus",
          "readingTimestampIso",
          "ingestDate",
          "pruneBucketKey",
          "rainfallSeverity",
          "dataQualityStatus",
          "hasPartialSensorFailure",
          "isOfflineSensor",
          "isStaleReading"
        ]
      }
    },
    "rfRejectedArray": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "rowNumberText": { "type": "string" },
          "stationId": { "type": "string" },
          "graphStationKeyRaw": { "type": "string" },
          "stationName": { "type": "string" },
          "district": { "type": "string" },
          "readingTimestampRaw": { "type": "string" },
          "rejectionReason": { "type": "string" }
        },
        "required": ["rowNumberText", "rejectionReason"]
      }
    }
  },
  "required": [
    "status",
    "stateCode",
    "rowsExtracted",
    "rowsParsed",
    "rowsInserted",
    "rowsQuarantined",
    "rowsRejectedMalformed",
    "newRows",
    "severeRainfallAlerts",
    "quarantinedRows",
    "rejectedRows"
  ]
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
    "ingestDate": { "type": "string" },
    "rowsExtracted": { "type": "integer" },
    "rowsParsed": { "type": "integer" },
    "rowsInserted": { "type": "integer" },
    "rowsDeduplicated": { "type": "integer" },
    "rowsQuarantined": { "type": "integer" },
    "rowsRejectedMalformed": { "type": "integer" },
    "offlineSensorCount": { "type": "integer" },
    "thresholdAnomalyCount": { "type": "integer" },
    "staleReadingCount": { "type": "integer" },
    "identityCollisionCount": { "type": "integer" },
    "missingSourceIdCount": { "type": "integer" },
    "dangerCount": { "type": "integer" },
    "warningCount": { "type": "integer" },
    "alertCount": { "type": "integer" },
    "diagnosticMessage": { "type": "string" },
    "newRows": { "$ref": "#/definitions/wlRowArray" },
    "breachedStations": { "$ref": "#/definitions/wlRowArray" },
    "quarantinedRows": { "$ref": "#/definitions/wlRejectedArray" },
    "rejectedRows": { "$ref": "#/definitions/wlRejectedArray" }
  },
  "definitions": {
    "wlRowArray": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "compositeKey": { "type": "string" },
          "stationKey": { "type": "string" },
          "stateCode": { "type": "string" },
          "stationId": { "type": "string" },
          "graphStationKey": { "type": "string" },
          "graphStationKeyRaw": { "type": "string" },
          "identityResolutionStatus": { "type": "string" },
          "stationName": { "type": "string" },
          "district": { "type": "string" },
          "mainBasin": { "type": "string" },
          "subBasin": { "type": "string" },
          "readingTimestampIso": { "type": "string" },
          "partitionDate": { "type": "string" },
          "ingestDate": { "type": "string" },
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
          "thresholdAnomalyType": { "type": "string" },
          "thresholdValidationStatus": { "type": "string" },
          "isOfflineSensor": { "type": "boolean" },
          "isStaleReading": { "type": "boolean" },
          "readingAgeMinutes": { "type": "integer" },
          "ingestRunId": { "type": "string" },
          "rawSnapshotPath": { "type": "string" }
        },
        "required": [
          "compositeKey",
          "stationKey",
          "stationId",
          "identityResolutionStatus",
          "readingTimestampIso",
          "ingestDate",
          "pruneBucketKey",
          "alertStatus",
          "thresholdAnomalyFlag",
          "thresholdAnomalyType",
          "thresholdValidationStatus",
          "isOfflineSensor",
          "isStaleReading"
        ]
      }
    },
    "wlRejectedArray": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "rowNumberText": { "type": "string" },
          "stationId": { "type": "string" },
          "graphStationKeyRaw": { "type": "string" },
          "stationName": { "type": "string" },
          "district": { "type": "string" },
          "readingTimestampRaw": { "type": "string" },
          "rejectionReason": { "type": "string" }
        },
        "required": ["rowNumberText", "rejectionReason"]
      }
    }
  },
  "required": [
    "status",
    "stateCode",
    "rowsExtracted",
    "rowsParsed",
    "rowsInserted",
    "rowsQuarantined",
    "rowsRejectedMalformed",
    "newRows",
    "breachedStations",
    "quarantinedRows",
    "rejectedRows"
  ]
}
```
