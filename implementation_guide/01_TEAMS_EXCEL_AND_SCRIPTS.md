# Step 1: Teams, Excel Workbooks & Office Scripts

Create your storage folder in Microsoft Teams, build two blank Excel tables in the browser, and save two simplified Office Scripts into SharePoint.

---

## 1. Create a Microsoft Team and `FloodData` Folder

1. Open Microsoft Teams in your browser (`https://teams.microsoft.com`).
2. Click **Teams** on the left sidebar -> click **+** (or **Join or create a team**) -> **Create team**.
3. Choose **From scratch** -> **Private**.
4. Name the team `Flood Telemetry` -> click **Create** (skip adding members for now or add teammates).
5. Open the **General** channel -> click the **Files** tab -> click **Open in SharePoint**.
6. Copy the SharePoint site URL from your browser address bar (for example, `https://<your-tenant>.sharepoint.com/sites/FloodTelemetry`). You will select this site later in Power Automate, Power BI, and Copilot Studio.
7. Inside the **Documents** library, click **+ New** -> **Folder** -> name it `FloodData` -> click **Create**.
8. Click `FloodData` to open the folder.

---

## 2. Create 2 Excel Workbooks Inside `Documents/FloodData/`

Create both workbooks directly in the browser from inside `Documents/FloodData/`.

### Workbook 1: `Rainfall_Data.xlsx`

1. Inside `Documents/FloodData/`, click **+ New** -> **Excel workbook**.
2. Click the workbook title at the top of the window (`Book.xlsx`) and rename it to `Rainfall_Data`.
3. Double-click the `Sheet1` tab at the bottom -> rename it to `Rainfall`.
4. Enter these exact 10 column headers in row 1 (`A1` through `J1`):

| A1 | B1 | C1 | D1 | E1 | F1 | G1 | H1 | I1 | J1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CompositeKey` | `StationKey` | `StateCode` | `StationID` | `StationName` | `District` | `LastUpdated` | `RainMidnightMm` | `Rain1HrMm` | `ScrapedAtUtc` |

5. Select cells `A1:J1` -> click **Insert** -> **Table**.
6. Check **My table has headers** -> click **OK**.
7. Click the **Table Design** tab -> change **Table Name** to `tblRainfall` -> press **Enter**.

### Workbook 2: `WaterLevel_Data.xlsx`

1. Return to `Documents/FloodData/` in SharePoint -> click **+ New** -> **Excel workbook**.
2. Click the workbook title at the top and rename it to `WaterLevel_Data`.
3. Double-click the `Sheet1` tab at the bottom -> rename it to `WaterLevel`.
4. Enter these exact 15 column headers in row 1 (`A1` through `O1`):

| A1 | B1 | C1 | D1 | E1 | F1 | G1 | H1 | I1 | J1 | K1 | L1 | M1 | N1 | O1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `CompositeKey` | `StationKey` | `StateCode` | `StationID` | `StationName` | `District` | `MainBasin` | `LastUpdated` | `WaterLevelM` | `NormalM` | `AlertM` | `WarningM` | `DangerM` | `Status` | `ScrapedAtUtc` |

5. Select cells `A1:O1` -> click **Insert** -> **Table** -> check **My table has headers** -> click **OK**.
6. Click the **Table Design** tab -> change **Table Name** to `tblWaterLevel` -> press **Enter**.

> **Watch out:** Keep the worksheet names (`Rainfall`, `WaterLevel`) and table names (`tblRainfall`, `tblWaterLevel`) exact. Close both Excel browser tabs before running Power Automate so Excel Online does not lock the workbooks (`HTTP 423`).

---

## 3. Save Both Office Scripts into SharePoint

1. Open `Rainfall_Data.xlsx` in Excel Online.
2. Click the **Automate** tab -> click **New Script**.
3. Delete the starter `function main` code in the Code Editor pane.
4. Paste the complete `parseRainfall.ts` code from Section 4 below.
5. Click the script title (`Script 1`) at the top of the Code Editor -> rename it to `parseRainfall` -> click **Save script**.
6. Move the script out of your personal OneDrive into SharePoint so it lives beside your data:
   - Click **More options (`...`)** next to the script name (or **Automate** -> **View Scripts** -> `...` -> **Move script**).
   - Click **More places...** -> select your `Flood Telemetry` SharePoint site -> **Documents** -> **FloodData** -> click **Save**.
   - Excel saves the script as `parseRainfall.osts`.
7. Open `WaterLevel_Data.xlsx` in Excel Online and repeat steps 2–6 using `parseWaterLevel.ts` from Section 5, naming it `parseWaterLevel` and saving it to `Documents/FloodData/parseWaterLevel.osts`.

> **Watch out:** Once you move scripts into SharePoint, Power Automate must use the **Run script from SharePoint library** action. The regular **Run script** action only looks inside your personal OneDrive.

---

## 4. Office Script 1: `parseRainfall.ts`

```typescript
interface ParsedCell {
  innerHtml: string;
}

interface RainfallResult {
  status: string;
  stateCode: string;
  rowsParsed: number;
  rowsInserted: number;
  rowsSkippedDuplicate: number;
  message: string;
}

type CellValue = string | number | boolean;

function main(
  workbook: ExcelScript.Workbook,
  rawHtml: string,
  stateCode: string
): RainfallResult {
  const state = (stateCode || "").trim().toUpperCase();
  const scrapedAtUtc = new Date().toISOString();

  if (!rawHtml || !/id=['"]?normaltable1['"]?/i.test(rawHtml)) {
    return {
      status: "NO_TABLE",
      stateCode: state,
      rowsParsed: 0,
      rowsInserted: 0,
      rowsSkippedDuplicate: 0,
      message: "Table normaltable1 not found in HTML."
    };
  }

  const sheet = workbook.getWorksheet("Rainfall");
  const table = workbook.getTable("tblRainfall");
  if (!sheet || !table) {
    return {
      status: "MISSING_EXCEL_TABLE",
      stateCode: state,
      rowsParsed: 0,
      rowsInserted: 0,
      rowsSkippedDuplicate: 0,
      message: "Worksheet 'Rainfall' or table 'tblRainfall' not found."
    };
  }

  const tableHtml = isolateNormalTable(rawHtml);
  // Split on first cell of each row so orphan </tr> tags do not break parsing.
  const rowChunks = tableHtml.split(/(?=<td\b[^>]*\bdata-th=['"]No['"][^>]*>)/i);
  if (rowChunks.length <= 1) {
    return {
      status: "EMPTY_TABLE",
      stateCode: state,
      rowsParsed: 0,
      rowsInserted: 0,
      rowsSkippedDuplicate: 0,
      message: "No station rows found inside normaltable1."
    };
  }

  const seenKeys = loadExistingCompositeKeys(table);
  const rowsToInsert: CellValue[][] = [];
  let rowsParsed = 0;
  let rowsSkippedDuplicate = 0;

  for (let i = 1; i < rowChunks.length; i++) {
    const cells = extractTdCells(rowChunks[i]);
    if (cells.length < 13) {
      continue;
    }

    const rowNo = cleanText(cells[0].innerHtml);
    const stationId = cleanText(cells[1].innerHtml);
    const stationName = cleanText(cells[2].innerHtml);
    const district = cleanText(cells[3].innerHtml);
    const lastUpdated = parseMytDateToIso(cleanText(cells[4].innerHtml));
    if (!lastUpdated) {
      continue;
    }

    const graphKey = extractGraphKey(cells[11].innerHtml);
    const stationKey = buildStationKey("RF", state, graphKey, stationId, rowNo || String(i));
    const compositeKey = `${stationKey}|${lastUpdated}`;

    // Keep Midnight (col 12) and 1-Hour (col 13) rainfall strictly separate.
    const rainMidnightMm = parseRainfallNumber(cleanText(cells[11].innerHtml));
    const rain1HrMm = parseRainfallNumber(cleanText(cells[12].innerHtml));

    rowsParsed++;

    if (seenKeys.has(compositeKey)) {
      rowsSkippedDuplicate++;
      continue;
    }

    seenKeys.add(compositeKey);
    rowsToInsert.push([
      compositeKey,
      stationKey,
      state,
      stationId,
      stationName,
      district,
      lastUpdated,
      rainMidnightMm === null ? "" : rainMidnightMm,
      rain1HrMm === null ? "" : rain1HrMm,
      scrapedAtUtc
    ]);
  }

  if (rowsToInsert.length > 0) {
    appendRowsChunked(sheet, table, rowsToInsert, [0, 1, 2, 3, 4, 5, 6, 9], [7, 8], 250);
  }

  return {
    status: "OK",
    stateCode: state,
    rowsParsed,
    rowsInserted: rowsToInsert.length,
    rowsSkippedDuplicate,
    message: `Parsed ${rowsParsed}, inserted ${rowsToInsert.length}, skipped ${rowsSkippedDuplicate} duplicates.`
  };
}

function isolateNormalTable(rawHtml: string): string {
  const start = rawHtml.match(/<table\b[^>]*\bid=['"]?normaltable1['"]?[^>]*>/i);
  if (!start || start.index === undefined) {
    return "";
  }
  const fromStart = rawHtml.slice(start.index);
  const close = fromStart.match(/<\/table\s*>/i);
  return close && close.index !== undefined
    ? fromStart.slice(0, close.index + close[0].length)
    : fromStart;
}

function extractTdCells(rowChunk: string): ParsedCell[] {
  const cells: ParsedCell[] = [];
  const regex = /<td\b[^>]*>([\s\S]*?)(?:<\/td\s*>|(?=<td\b|<\/tr\b|<tr\b|<\/tbody\b|<\/table\b))/gi;
  let match: RegExpExecArray | null = regex.exec(rowChunk);
  while (match !== null) {
    cells.push({ innerHtml: match[1] });
    match = regex.exec(rowChunk);
  }
  return cells;
}

function cleanText(fragment: string): string {
  return fragment
    .replace(/<[^>]*>/g, " ")
    .replace(/&nbsp;/gi, " ")
    .replace(/&amp;/gi, "&")
    .replace(/&lt;/gi, "<")
    .replace(/&gt;/gi, ">")
    .replace(/&quot;/gi, "\"")
    .replace(/&#39;|&apos;/gi, "'")
    .replace(/\s+/g, " ")
    .trim();
}

function extractGraphKey(cellHtml: string): string {
  const match = cellHtml.match(/stationid=([^&'">]+)/i);
  if (!match || !match[1]) {
    return "";
  }
  let raw = match[1];
  try {
    raw = decodeURIComponent(raw);
  } catch {
    // Keep raw value if percent-encoding is malformed.
  }
  return raw.trim().replace(/_+$/, "").replace(/\s+/g, "_").toUpperCase();
}

function buildStationKey(
  prefix: string,
  state: string,
  graphKey: string,
  stationId: string,
  rowFallback: string
): string {
  if (graphKey.length > 0) {
    return `${prefix}|${state}|${graphKey}`;
  }
  const lowered = stationId.trim().toLowerCase();
  const isPlaceholder =
    lowered.length === 0 ||
    lowered === "no data" ||
    lowered === "-" ||
    lowered === "n/a" ||
    lowered === "null";
  if (!isPlaceholder) {
    return `${prefix}|${state}|${stationId.trim().toUpperCase()}`;
  }
  return `${prefix}|${state}|ROW_${rowFallback}`;
}

function parseMytDateToIso(raw: string): string | null {
  const m = raw.match(/^(\d{2})\/(\d{2})\/(\d{4})\s+(\d{2}):(\d{2})(?::(\d{2}))?$/);
  if (!m) {
    return null;
  }
  const sec = m[6] ? m[6] : "00";
  return `${m[3]}-${m[2]}-${m[1]}T${m[4]}:${m[5]}:${sec}+08:00`;
}

function parseRainfallNumber(text: string): number | null {
  if (!text || text === "-" || text.toUpperCase() === "N/A") {
    return null;
  }
  const value = Number(text.replace(/,/g, "").trim());
  if (!Number.isFinite(value) || value <= -999 || value < 0) {
    return null;
  }
  return Math.round(value * 100) / 100;
}

function loadExistingCompositeKeys(table: ExcelScript.Table): Set<string> {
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
  const colRange = keyCol.getRangeBetweenHeaderAndTotal();
  const startRow = colRange.getRowIndex();
  const colIdx = colRange.getColumnIndex();
  const sheet = table.getWorksheet();
  const sliceSize = 15000;

  for (let offset = 0; offset < rowCount; offset += sliceSize) {
    const count = Math.min(sliceSize, rowCount - offset);
    const texts = sheet.getRangeByIndexes(startRow + offset, colIdx, count, 1).getTexts();
    for (let i = 0; i < texts.length; i++) {
      const k = texts[i][0] ? texts[i][0].trim() : "";
      if (k.length > 0) {
        keys.add(k);
      }
    }
  }
  return keys;
}

function appendRowsChunked(
  sheet: ExcelScript.Worksheet,
  table: ExcelScript.Table,
  rows: CellValue[][],
  textCols: number[],
  numCols: number[],
  chunkSize: number
): void {
  const headerRange = table.getHeaderRowRange();
  const headerRow = headerRange.getRowIndex();
  const startCol = headerRange.getColumnIndex();

  for (let offset = 0; offset < rows.length; offset += chunkSize) {
    const chunk = rows.slice(offset, offset + chunkSize);
    const insertRow = headerRow + 1 + table.getRowCount();

    // Set text format BEFORE addRows so leading-zero StationIDs stay text.
    for (let c = 0; c < textCols.length; c++) {
      sheet
        .getRangeByIndexes(insertRow, startCol + textCols[c], chunk.length, 1)
        .setNumberFormat("@");
    }
    for (let c = 0; c < numCols.length; c++) {
      sheet
        .getRangeByIndexes(insertRow, startCol + numCols[c], chunk.length, 1)
        .setNumberFormat("0.00");
    }

    table.addRows(-1, chunk);
  }
}
```

---

## 5. Office Script 2: `parseWaterLevel.ts`

```typescript
interface ParsedWlCell {
  dataTh: string;
  innerHtml: string;
  text: string;
}

interface WaterLevelResult {
  status: string;
  stateCode: string;
  rowsParsed: number;
  rowsInserted: number;
  rowsSkippedDuplicate: number;
  message: string;
}

type CellValue = string | number | boolean;

function main(
  workbook: ExcelScript.Workbook,
  rawHtml: string,
  stateCode: string
): WaterLevelResult {
  const state = (stateCode || "").trim().toUpperCase();
  const scrapedAtUtc = new Date().toISOString();

  if (!rawHtml || !/id=['"]?normaltable1['"]?/i.test(rawHtml)) {
    return {
      status: "NO_TABLE",
      stateCode: state,
      rowsParsed: 0,
      rowsInserted: 0,
      rowsSkippedDuplicate: 0,
      message: "Table normaltable1 not found in HTML."
    };
  }

  const sheet = workbook.getWorksheet("WaterLevel");
  const table = workbook.getTable("tblWaterLevel");
  if (!sheet || !table) {
    return {
      status: "MISSING_EXCEL_TABLE",
      stateCode: state,
      rowsParsed: 0,
      rowsInserted: 0,
      rowsSkippedDuplicate: 0,
      message: "Worksheet 'WaterLevel' or table 'tblWaterLevel' not found."
    };
  }

  const tableHtml = isolateNormalTable(rawHtml);
  // Split on <tr class='item'> to bypass orphan </tr> tags before data rows.
  const rowChunks = tableHtml.split(/(?=<tr\b[^>]*class=['"][^'"]*\bitem\b[^'"]*['"][^>]*>)/i);
  if (rowChunks.length <= 1) {
    return {
      status: "EMPTY_TABLE",
      stateCode: state,
      rowsParsed: 0,
      rowsInserted: 0,
      rowsSkippedDuplicate: 0,
      message: "No station rows found inside normaltable1."
    };
  }

  const seenKeys = loadExistingCompositeKeys(table);
  const rowsToInsert: CellValue[][] = [];
  let rowsParsed = 0;
  let rowsSkippedDuplicate = 0;

  for (let i = 1; i < rowChunks.length; i++) {
    const cells = extractWlCells(rowChunks[i]);
    if (cells.length < 12) {
      continue;
    }

    const byTh = new Map<string, ParsedWlCell>();
    for (let c = 0; c < cells.length; c++) {
      if (cells[c].dataTh.length > 0) {
        byTh.set(cells[c].dataTh, cells[c]);
      }
    }

    const rowNo = pickCell(byTh, cells, ["no"], 0).text;
    const stationId = pickCell(byTh, cells, ["station id"], 1).text;
    const stationName = pickCell(byTh, cells, ["station name"], 2).text;
    const district = pickCell(byTh, cells, ["district"], 3).text;
    const mainBasin = pickCell(byTh, cells, ["main basin (mm)", "main basin"], 4).text;
    const lastUpdated = parseMytDateToIso(pickCell(byTh, cells, ["last update"], 6).text);
    if (!lastUpdated) {
      continue;
    }

    const wlCell = pickCell(byTh, cells, ["wl"], 7);
    const graphKey = extractGraphKey(wlCell.innerHtml);
    const stationKey = buildStationKey("WL", state, graphKey, stationId, rowNo || String(i));
    const compositeKey = `${stationKey}|${lastUpdated}`;

    const waterLevelM = parseWlNumber(wlCell.text);
    const normalM = parseWlNumber(pickCell(byTh, cells, ["normal"], 8).text);
    const alertM = parseWlNumber(pickCell(byTh, cells, ["alert"], 9).text);
    const warningM = parseWlNumber(pickCell(byTh, cells, ["warning"], 10).text);
    const dangerM = parseWlNumber(pickCell(byTh, cells, ["danger"], 11).text);
    const status = computeStatus(waterLevelM, alertM, warningM, dangerM);

    rowsParsed++;

    if (seenKeys.has(compositeKey)) {
      rowsSkippedDuplicate++;
      continue;
    }

    seenKeys.add(compositeKey);
    rowsToInsert.push([
      compositeKey,
      stationKey,
      state,
      stationId,
      stationName,
      district,
      mainBasin,
      lastUpdated,
      waterLevelM === null ? "" : waterLevelM,
      normalM === null ? "" : normalM,
      alertM === null ? "" : alertM,
      warningM === null ? "" : warningM,
      dangerM === null ? "" : dangerM,
      status,
      scrapedAtUtc
    ]);
  }

  if (rowsToInsert.length > 0) {
    appendRowsChunked(
      sheet,
      table,
      rowsToInsert,
      [0, 1, 2, 3, 4, 5, 6, 7, 13, 14],
      [8, 9, 10, 11, 12],
      250
    );
  }

  return {
    status: "OK",
    stateCode: state,
    rowsParsed,
    rowsInserted: rowsToInsert.length,
    rowsSkippedDuplicate,
    message: `Parsed ${rowsParsed}, inserted ${rowsToInsert.length}, skipped ${rowsSkippedDuplicate} duplicates.`
  };
}

function isolateNormalTable(rawHtml: string): string {
  const start = rawHtml.match(/<table\b[^>]*\bid=['"]?normaltable1['"]?[^>]*>/i);
  if (!start || start.index === undefined) {
    return "";
  }
  const fromStart = rawHtml.slice(start.index);
  const close = fromStart.match(/<\/table\s*>/i);
  return close && close.index !== undefined
    ? fromStart.slice(0, close.index + close[0].length)
    : fromStart;
}

function extractWlCells(rowChunk: string): ParsedWlCell[] {
  const cells: ParsedWlCell[] = [];
  const regex = /<td\b([^>]*)>([\s\S]*?)(?:<\/td\s*>|(?=<td\b|<\/tr\b|<tr\b|<\/tbody\b|<\/table\b))/gi;
  let match: RegExpExecArray | null = regex.exec(rowChunk);
  while (match !== null) {
    const attr = match[1];
    const innerHtml = match[2];
    const thMatch = attr.match(/\bdata-th=['"]([^'"]*)['"]/i);
    cells.push({
      dataTh: thMatch && thMatch[1] ? thMatch[1].trim().toLowerCase() : "",
      innerHtml,
      text: cleanText(innerHtml)
    });
    match = regex.exec(rowChunk);
  }
  return cells;
}

function pickCell(
  byTh: Map<string, ParsedWlCell>,
  cells: ParsedWlCell[],
  keys: string[],
  fallbackIndex: number
): ParsedWlCell {
  for (let i = 0; i < keys.length; i++) {
    const found = byTh.get(keys[i]);
    if (found) {
      return found;
    }
  }
  return cells[fallbackIndex];
}

function cleanText(fragment: string): string {
  return fragment
    .replace(/<[^>]*>/g, " ")
    .replace(/&nbsp;/gi, " ")
    .replace(/&amp;/gi, "&")
    .replace(/&lt;/gi, "<")
    .replace(/&gt;/gi, ">")
    .replace(/&quot;/gi, "\"")
    .replace(/&#39;|&apos;/gi, "'")
    .replace(/\s+/g, " ")
    .trim();
}

function extractGraphKey(cellHtml: string): string {
  const match = cellHtml.match(/stationid=([^&'">]+)/i);
  if (!match || !match[1]) {
    return "";
  }
  let raw = match[1];
  try {
    raw = decodeURIComponent(raw);
  } catch {
    // Keep raw value if percent-encoding is malformed.
  }
  return raw.trim().replace(/_+$/, "").replace(/\s+/g, "_").toUpperCase();
}

function buildStationKey(
  prefix: string,
  state: string,
  graphKey: string,
  stationId: string,
  rowFallback: string
): string {
  if (graphKey.length > 0) {
    return `${prefix}|${state}|${graphKey}`;
  }
  const lowered = stationId.trim().toLowerCase();
  const isPlaceholder =
    lowered.length === 0 ||
    lowered === "no data" ||
    lowered === "-" ||
    lowered === "n/a" ||
    lowered === "null";
  if (!isPlaceholder) {
    return `${prefix}|${state}|${stationId.trim().toUpperCase()}`;
  }
  return `${prefix}|${state}|ROW_${rowFallback}`;
}

function parseMytDateToIso(raw: string): string | null {
  const m = raw.match(/^(\d{2})\/(\d{2})\/(\d{4})\s+(\d{2}):(\d{2})(?::(\d{2}))?$/);
  if (!m) {
    return null;
  }
  const sec = m[6] ? m[6] : "00";
  return `${m[3]}-${m[2]}-${m[1]}T${m[4]}:${m[5]}:${sec}+08:00`;
}

function parseWlNumber(text: string): number | null {
  if (!text || text === "-" || text.toUpperCase() === "N/A") {
    return null;
  }
  const value = Number(text.replace(/,/g, "").trim());
  // Preserve negative water levels (e.g., -0.52) and 0.00 thresholds; drop -999/-9999 sentinels.
  if (!Number.isFinite(value) || value <= -999 || value < -100) {
    return null;
  }
  return Math.round(value * 100) / 100;
}

function computeStatus(
  waterLevelM: number | null,
  alertM: number | null,
  warningM: number | null,
  dangerM: number | null
): string {
  if (waterLevelM === null) {
    return "Offline";
  }
  if (
    alertM === null ||
    warningM === null ||
    dangerM === null ||
    (alertM === 0 && warningM === 0 && dangerM === 0)
  ) {
    return "NoThreshold";
  }
  if (!(alertM < warningM && warningM < dangerM)) {
    return waterLevelM < Math.min(alertM, warningM, dangerM)
      ? "Normal"
      : "CheckThresholds";
  }
  if (waterLevelM >= dangerM) {
    return "Danger";
  }
  if (waterLevelM >= warningM) {
    return "Warning";
  }
  if (waterLevelM >= alertM) {
    return "Alert";
  }
  return "Normal";
}

function loadExistingCompositeKeys(table: ExcelScript.Table): Set<string> {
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
  const colRange = keyCol.getRangeBetweenHeaderAndTotal();
  const startRow = colRange.getRowIndex();
  const colIdx = colRange.getColumnIndex();
  const sheet = table.getWorksheet();
  const sliceSize = 15000;

  for (let offset = 0; offset < rowCount; offset += sliceSize) {
    const count = Math.min(sliceSize, rowCount - offset);
    const texts = sheet.getRangeByIndexes(startRow + offset, colIdx, count, 1).getTexts();
    for (let i = 0; i < texts.length; i++) {
      const k = texts[i][0] ? texts[i][0].trim() : "";
      if (k.length > 0) {
        keys.add(k);
      }
    }
  }
  return keys;
}

function appendRowsChunked(
  sheet: ExcelScript.Worksheet,
  table: ExcelScript.Table,
  rows: CellValue[][],
  textCols: number[],
  numCols: number[],
  chunkSize: number
): void {
  const headerRange = table.getHeaderRowRange();
  const headerRow = headerRange.getRowIndex();
  const startCol = headerRange.getColumnIndex();

  for (let offset = 0; offset < rows.length; offset += chunkSize) {
    const chunk = rows.slice(offset, offset + chunkSize);
    const insertRow = headerRow + 1 + table.getRowCount();

    // Set text format BEFORE addRows so leading-zero StationIDs stay text.
    for (let c = 0; c < textCols.length; c++) {
      sheet
        .getRangeByIndexes(insertRow, startCol + textCols[c], chunk.length, 1)
        .setNumberFormat("@");
    }
    for (let c = 0; c < numCols.length; c++) {
      sheet
        .getRangeByIndexes(insertRow, startCol + numCols[c], chunk.length, 1)
        .setNumberFormat("0.00");
    }

    table.addRows(-1, chunk);
  }
}
```

---

## 6. Quick 1-Minute Test in Excel Online

Click **Run** inside the Code Editor pane to test each script with sample `JHR` HTML before building the flow. Excel opens a prompt asking for `rawHtml` and `stateCode`.

### Test `parseRainfall` (inside `Rainfall_Data.xlsx`)

1. Click **Run** -> enter `stateCode`: `JHR`
2. Paste this sample into `rawHtml` and click **Run**:

```html
<table class='normaltable' id='normaltable1'><thead><tr><th>Bil.</th></tr></thead><tbody></tr><td data-th='No'>1</td><td>0320091RF</td><td>Kg. Kabong</td><td>Pontian</td><td>13/12/2026 23:15:00</td><td>-9999.0</td><td>0.0</td><td>12.0</td><td>0.0</td><td>5.0</td><td>-9999.0</td><td><a href='/index.php/rf-graph/?stationid=1534013'>65.0</a></td><td class='info'>0.0</a></td></tr><td data-th='No'>2</td><td>2027001</td><td>Telok Rimba</td><td>Tangkak</td><td>13/12/2026 23:15:00</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td><a href='/index.php/rf-graph/?stationid=SG MUAR'>-9999.0</a></td><td class='info'>-</a></td></tbody></table>
```

3. **Check the sheet:**
   - Row 1 (`0320091RF`): keeps its leading zero, `RainMidnightMm` = `65.00`, `Rain1HrMm` = `0.00`.
   - Row 2 (`2027001`): `StationKey` = `RF|JHR|SG_MUAR`, and both `RainMidnightMm` and `Rain1HrMm` are blank (not `0`).
4. Click **Run** a second time with the same inputs -> the output message shows `Parsed 2, inserted 0, skipped 2 duplicates`.
5. Select the 2 test rows -> right-click -> **Delete** -> **Table Rows**.

### Test `parseWaterLevel` (inside `WaterLevel_Data.xlsx`)

1. Click **Run** -> enter `stateCode`: `JHR`
2. Paste this sample into `rawHtml` and click **Run**:

```html
<table class='normaltable-fluid' border='1' id='normaltable1'><tbody></tr></tr><tr class='item'><td data-th='No'>1</td><td data-th='Station ID'>0200012</td><td data-th='Station Name'>Sg. Muar di Kg. Awat</td><td data-th='District'>Segamat</td><td data-th='Main Basin (mm)'>Sg. Muar</td><td data-th='Sub River Basin (mm)'>Sg. Muar</td><td data-th='Last Update'>13/12/2026 23:15</td><td data-th='wl' id='alert'><a href='/index.php/wl-graph/?stationid=2626003_' id='wl'>17.50</a></td><td data-th='Normal'>18.00</td><td data-th='Alert'>16.92</td><td data-th='Warning'>17.32</td><td data-th='Danger'>17.92</td></tr><tr class='item'><td data-th='No'>2</td><td data-th='Station ID'>0340761WL</td><td data-th='Station Name'>Sg. Contoh F2</td><td data-th='District'>Johor Bahru</td><td data-th='Main Basin (mm)'>Sg. Skudai</td><td data-th='Sub River Basin (mm)'>Sg. Skudai</td><td data-th='Last Update'>13/12/2026 23:15</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=SG MUAR' id='wl'>-0.52</a></td><td data-th='Normal'>-</td><td data-th='Alert'>-</td><td data-th='Warning'>-</td><td data-th='Danger'>-</td></tr></tbody></table></table>
```

3. **Check the sheet:**
   - Row 1 (`0200012`): keeps its leading zero, `StationKey` = `WL|JHR|2626003`, `Status` = `Warning`.
   - Row 2 (`0340761WL`): `WaterLevelM` = `-0.52`, all 4 threshold columns are blank (not `0`), `Status` = `NoThreshold`.
4. Click **Run** a second time with the same inputs -> the output message shows `Parsed 2, inserted 0, skipped 2 duplicates`.
5. Select the 2 test rows -> right-click -> **Delete** -> **Table Rows**.
6. **Close both Excel browser tabs** before moving to Step 2.
