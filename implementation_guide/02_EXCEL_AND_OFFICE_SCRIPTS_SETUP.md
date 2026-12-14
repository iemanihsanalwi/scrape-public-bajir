# Guide 02: Excel Online Staging Workbooks & Office Scripts Setup

In this guide, you will create the two 48-hour Excel Online staging workbooks inside `Excel_Staging_Workbooks`, paste the three TypeScript Office Scripts directly inside Excel Online, save them into `Excel_Staging_Workbooks/Scripts/`, and run browser-only unit tests using Fixture A and Fixture B.

> **Watch out:** Excel Online is ONLY a 48-hour parse and deduplication buffer (not a long-term archive). Never combine Rainfall and Water Level into the same workbook, and never open these workbooks for manual editing while flows are running—Excel Online allows only one writer at a time.

---

## 1. Create Workbook 1: `FloodTelemetry_Rainfall_Staging.xlsx`

1. Open `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` -> **Site contents** -> open **`Excel_Staging_Workbooks`**.
2. Click **+ New** -> **Excel workbook**.
3. Click the file name at the top-left (currently `Book.xlsx`), rename it to **`FloodTelemetry_Rainfall_Staging`**, and press **Enter** (`FloodTelemetry_Rainfall_Staging.xlsx`).
4. Double-click the bottom worksheet tab (`Sheet1`), rename it to **`Rainfall_Staging`**, and press **Enter**.
5. Click cell **`A1`** and type the exact 28 column headers below across **`A1` through `AB1`** (exact spelling and capitalization, zero extra spaces):

| Cell | Col Index | Exact Header | NumberFormat |
| :--- | :--- | :--- | :--- |
| `A1` | `0` | `CompositeKey` | `@` (Text) |
| `B1` | `1` | `StationKey` | `@` (Text) |
| `C1` | `2` | `StateCode` | `@` (Text) |
| `D1` | `3` | `StationID` | `@` (Text) |
| `E1` | `4` | `GraphStationKey` | `@` (Text) |
| `F1` | `5` | `IdentityResolutionStatus` | `@` (Text) |
| `G1` | `6` | `StationName` | General |
| `H1` | `7` | `District` | General |
| `I1` | `8` | `ReadingTimestampISO` | `@` (Text) |
| `J1` | `9` | `PartitionDate` | `@` (Text) |
| `K1` | `10` | `IngestDate` | `@` (Text) |
| `L1` | `11` | `DailyDatesCsv` | `@` (Text) |
| `M1` | `12` | `RainT6Mm` | `0.00` |
| `N1` | `13` | `RainT5Mm` | `0.00` |
| `O1` | `14` | `RainT4Mm` | `0.00` |
| `P1` | `15` | `RainT3Mm` | `0.00` |
| `Q1` | `16` | `RainT2Mm` | `0.00` |
| `R1` | `17` | `RainT1Mm` | `0.00` |
| `S1` | `18` | `RainMidnightMm` | `0.00` |
| `T1` | `19` | `Rain1HrMm` | `0.00` |
| `U1` | `20` | `RainfallSeverity` | General |
| `V1` | `21` | `DataQualityStatus` | General |
| `W1` | `22` | `HasPartialSensorFailure` | General |
| `X1` | `23` | `IsOfflineSensor` | General |
| `Y1` | `24` | `IsStaleReading` | General |
| `Z1` | `25` | `IngestRunId` | `@` (Text) |
| `AA1` | `26` | `RawSnapshotPath` | `@` (Text) |
| `AB1` | `27` | `PruneBucketKey` | `@` (Text) |

6. Select range **`A1:AB2`** -> click **Insert** tab -> **Table** -> check **My table has headers** -> **OK**.
7. Click inside the table -> click **Table Design** (or **Table**) tab at the top -> change **Table Name** (left side) from `Table1` to **`tblRainfallReadings`** and press **Enter**.
8. Pre-format the text columns as Text (`@`) so leading zeros like `0200012` are never stripped:
   - Hold `Ctrl` and select columns `A`, `B`, `C`, `D`, `E`, `F`, `I`, `J`, `K`, `L`, `Z`, `AA`, `AB` (click the column letters at the very top).
   - Click **Home** tab -> Number Format dropdown (currently says `General`) -> select **Text**.
9. Keep this workbook tab open—you will create the Office Scripts right inside it in Section 3.

---

## 2. Create Workbook 2: `FloodTelemetry_WaterLevel_Staging.xlsx`

1. Return to `Excel_Staging_Workbooks` in SharePoint -> click **+ New** -> **Excel workbook**.
2. Rename the file to **`FloodTelemetry_WaterLevel_Staging`**.
3. Rename `Sheet1` to **`WaterLevel_Staging`**.
4. Enter the exact 29 headers across **`A1` through `AC1`**:

| Cell | Col Index | Exact Header | NumberFormat |
| :--- | :--- | :--- | :--- |
| `A1` | `0` | `CompositeKey` | `@` (Text) |
| `B1` | `1` | `StationKey` | `@` (Text) |
| `C1` | `2` | `StateCode` | `@` (Text) |
| `D1` | `3` | `StationID` | `@` (Text) |
| `E1` | `4` | `GraphStationKey` | `@` (Text) |
| `F1` | `5` | `IdentityResolutionStatus` | `@` (Text) |
| `G1` | `6` | `StationName` | General |
| `H1` | `7` | `District` | General |
| `I1` | `8` | `MainBasin` | General |
| `J1` | `9` | `SubBasin` | General |
| `K1` | `10` | `ReadingTimestampISO` | `@` (Text) |
| `L1` | `11` | `PartitionDate` | `@` (Text) |
| `M1` | `12` | `IngestDate` | `@` (Text) |
| `N1` | `13` | `WaterLevelM` | `0.00` |
| `O1` | `14` | `NormalM` | `0.00` |
| `P1` | `15` | `AlertM` | `0.00` |
| `Q1` | `16` | `WarningM` | `0.00` |
| `R1` | `17` | `DangerM` | `0.00` |
| `S1` | `18` | `AlertStatus` | General |
| `T1` | `19` | `DistanceToDangerM` | `0.00` |
| `U1` | `20` | `SourceCssStatusId` | `@` (Text) |
| `V1` | `21` | `ThresholdAnomalyFlag` | General |
| `W1` | `22` | `ThresholdAnomalyType` | `@` (Text) |
| `X1` | `23` | `ThresholdValidationStatus` | `@` (Text) |
| `Y1` | `24` | `IsOfflineSensor` | General |
| `Z1` | `25` | `IsStaleReading` | General |
| `AA1` | `26` | `IngestRunId` | `@` (Text) |
| `AB1` | `27` | `RawSnapshotPath` | `@` (Text) |
| `AC1` | `28` | `PruneBucketKey` | `@` (Text) |

5. Select **`A1:AC2`** -> **Insert** -> **Table** -> check **My table has headers** -> **OK**.
6. Click **Table Design** -> rename **Table Name** to **`tblWaterLevelReadings`** and press **Enter**.
7. Hold `Ctrl` and select columns `A`, `B`, `C`, `D`, `E`, `F`, `K`, `L`, `M`, `U`, `W`, `X`, `AA`, `AB`, `AC` -> **Home** tab -> Number Format dropdown -> **Text**.

---

## 3. Create & Store the 3 Office Scripts in SharePoint

> **Watch out (Where Office Scripts Save by Default):**
> When you click **Automate -> New Script** in Excel Online, Microsoft saves the `.osts` script file into your **personal OneDrive** (`OneDrive -> Documents -> Office Scripts`) by default! If it stays in your personal OneDrive, service accounts `svc-floodtel-rf` and `svc-floodtel-wl` cannot run it. You MUST save or move all 3 scripts into `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry/Excel_Staging_Workbooks/Scripts/`.

### How to Create Each Script and Move It to SharePoint
1. In Excel Online (`FloodTelemetry_Rainfall_Staging.xlsx`), click **Automate** tab -> **New Script** (or **Create from code**).
2. Select all sample code in the Code Editor pane and delete it.
3. Paste the exact TypeScript code below, click the script name at the top of the Code Editor, rename it to the exact filename (for example, `parseRainfallHtml.ts`—Excel Online saves it as `parseRainfallHtml.osts`, which shows up cleanly in Power Automate), and click **Save script**.
4. **Move to SharePoint `Scripts/` folder:**
   - Click the **`...`** menu in the Office Scripts Code Editor -> **Save to SharePoint** (if available in your tenant), OR open your OneDrive in another browser tab -> **My files -> Documents -> Office Scripts** -> select the `.osts` script -> **Move to** -> select site **BCM-FloodTelemetry** -> **Excel_Staging_Workbooks** -> **Scripts** -> **Move here**.
   - To verify Power Automate can find it from SharePoint: open the `.osts` file directly from `Excel_Staging_Workbooks/Scripts/` or click **Automate -> All scripts** -> **This workbook / SharePoint** inside Excel Online.

### Script 1: `parseRainfallHtml.ts`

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

### Script 2: `parseWaterLevelHtml.ts`
Open `FloodTelemetry_WaterLevel_Staging.xlsx` -> **Automate -> New Script** -> paste this exact code, name it `parseWaterLevelHtml.ts`, save, and move into `Excel_Staging_Workbooks/Scripts/`.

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

### Script 3: `pruneStagingOlderThan48Hours.ts`
In Excel Online -> **Automate -> New Script** -> paste this exact code, name it `pruneStagingOlderThan48Hours.ts`, save, and move into `Excel_Staging_Workbooks/Scripts/`.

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

## 4. Browser-Only Unit Test Inside Excel Online (Fixtures A & B)

Before connecting Power Automate, test both parser scripts directly inside Excel Online using the exact POC fixtures from `07_TESTING_AUDIT_AND_ROLLOUT.md`.

### Test A: Rainfall (`parseRainfallHtml.ts` in `FloodTelemetry_Rainfall_Staging.xlsx`)
1. Open `FloodTelemetry_Rainfall_Staging.xlsx` -> **Automate** tab -> open **`parseRainfallHtml`** -> click **Run**.
2. Because `main()` has parameters, Excel Online pops up a parameter form right inside the Code Editor pane. Enter these values:
   - **`rawHtml`**: Copy and paste the exact HTML of Fixture A below:
```html
<!-- Preamble mimicking real searchresultrainfall.php -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<script src="/_abck-telemetry.js"></script>
<style>#normaltable1 td { text-align: center; }</style>
<div class='custyle' style='overflow: auto;'>
  <table class='normaltable' id='normaltable1'>
    <thead>
      <tr>
        <tr>
          <th rowspan='2'>Bil. </th><th rowspan='2'>ID Stesen</th><th rowspan='2'>Nama Stesen</th><th rowspan='2'>Daerah</th>
          <th rowspan='2'>Kemaskini Terakhir</th><th colspan='6'>Taburan Hujan Harian</th>
          <th rowspan='2'>Taburan Hujan dari Tengah Malam (13/12/2026)</th>
          <th rowspan='2'>Jumlah 1 Jam<br>(Terkini)</th>
        </tr>
        <tr>
          <th>07/12/2026</th><th>08/12/2026</th><th>09/12/2026</th><th>10/12/2026</th><th>11/12/2026</th><th>12/12/2026</th>
        </tr>
      </tr>
    </thead>
    <tbody>
      </tr></tr></tr>
      <td data-th='No'>15</td><td data-th='Station ID'>0200012</td><td>Jeti Kg. Tekam</td><td>Segamat</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>17.0</td><td>41.0</td><td>34.0</td><td>5.0</td><td>0.0</td><td><a href='/index.php/rf-graph/?stationid=27251' target='_blank'>4.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>8</td><td data-th='Station ID'>2430002</td><td>Empangan Juaseh</td><td>Segamat</td><td>13/12/2026 22:45:00</td><td>-9999.0</td><td>-9999.0</td><td>-9999.0</td><td>22.0</td><td>19.0</td><td>-9999.0</td><td><a href='/index.php/rf-graph/?stationid=2430002' target='_blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>25</td><td data-th='Station ID'>2027001</td><td>Air Hitam Bt. 15</td><td>Muar</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>0.0</td><td>0.0</td><td>14.0</td><td>0.0</td><td>46.0</td><td><a href='/index.php/rf-graph/?stationid=25905' target='_blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>28</td><td data-th='Station ID'>No Data</td><td>Parit Jawa</td><td>Muar</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>18.0</td><td>1.0</td><td>15.0</td><td>0.0</td><td>16.0</td><td><a href='/index.php/rf-graph/?stationid=26047' target='blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>37</td><td data-th='Station ID'>2027001</td><td>Telok Rimba</td><td>Tangkak</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>6.0</td><td>0.0</td><td>17.0</td><td>22.0</td><td>38.0</td><td><a href='/index.php/rf-graph/?stationid=SG MUAR' target='_blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>61</td><td data-th='Station ID'>1832001</td><td>Felda Air Hitam</td><td>Kluang</td><td>13/12/2026 22:45:00</td><td>18.0</td><td>1.0</td><td>6.0</td><td>25.0</td><td>29.0</td><td>2.0</td><td><a href='/index.php/rf-graph/?stationid=1932001' target='blank'>10.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>62</td><td data-th='Station ID'>1832001</td><td>Empangan Machap</td><td>Kluang</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>0.0</td><td>10.0</td><td>16.0</td><td>28.0</td><td>0.0</td><td><a href='/index.php/rf-graph/?stationid=1832001' target='blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>73</td><td data-th='Station ID'>1534013</td><td>Kg. Kabong</td><td>Pontian</td><td>13/12/2026 22:45:00</td><td>4.0</td><td>20.0</td><td>64.0</td><td>4.0</td><td>6.0</td><td>56.0</td><td><a href='/index.php/rf-graph/?stationid=KGKABONG' target='_blank'>65.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>119</td><td data-th='Station ID'>0320091RF</td><td>Ldg. Segamat (F2)</td><td>Segamat</td><td>13/12/2026 23:15:00</td><td>0.0</td><td>0.0</td><td>-9999.0</td><td>-9999.0</td><td>-9999.0</td><td>0.5</td><td><a href='/index.php/rf-graph/?stationid=26792' target='_blank'>0.5</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>158</td><td data-th='Station ID'>0360201RF</td><td>Pintu Pasang Surut Kg. Sg. Rengit (F2)</td><td>Batu Pahat</td><td>13/12/2026 03:45:00</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>1.0</td><td><a href='/index.php/rf-graph/?stationid=26868' target='_blank'>3.5</a></td><td class='info' id='normal'>1.0</td></tr>
      <td data-th='No'>221</td><td data-th='Station ID'>9999001</td><td>Synthetic Heavy Unclosed Cell</td><td>Segamat
      <td>13/12/2026 23:15:00</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td><a href='/index.php/rf-graph/?stationid=2626003_' target='_blank'>54.0</a></td><td class='info'>38.5</a></td></tr>
    </tbody>
  </table>
</div>
<footer><table id="footer-legend"><tr><td data-th='No'>99</td><td>FOOTER_JUNK</td></tr></table></footer>
```
   - **`stateCode`**: `JHR`
   - **`ingestRunId`**: `test-rf-001`
   - **`rawSnapshotPath`**: `/sites/BCM-FloodTelemetry/Raw_Telemetry_Snapshots/Rainfall/JHR/2026-12-13/test.html`
   - **`captureTimestampUtc`**: `2026-12-13T15:23:01Z`
3. Click **Run** and check the output JSON in the Code Editor console:
   - `status`: `"OK"`
   - `dailyDatesIso`: `["2026-12-07","2026-12-08","2026-12-09","2026-12-10","2026-12-11","2026-12-12"]`
   - `rowsExtracted`: `11`, `rowsParsed`: `11`, `rowsInserted`: `11`, `rowsDeduplicated`: `0`, `rowsQuarantined`: `0`, `rowsRejectedMalformed`: `0`
   - `partialSensorFailureCount`: `2` (`2430002` and `0320091RF`; `offlineSensorCount`: `0`)
   - `staleReadingCount`: `1` (`0360201RF` at `03:45:00`)
   - `identityCollisionCount`: `4` (`1832001` x2 and `2027001` x2 disambiguated into `RF|JHR|G:1932001`, `RF|JHR|G:1832001`, `RF|JHR|G:25905`, `RF|JHR|G:SG_MUAR`)
   - `missingSourceIdCount`: `1` (`Parit Jawa`, `"No Data"`, `RF|JHR|G:26047`)
   - `severeAlertCount`: `1` (`9999001` at `38.5` mm/1hr; `1534013` has `RainMidnightMm = 65.0` and `Rain1HrMm = 0.0` so it does NOT falsely alert)
4. Look at the Excel grid: verify cell `D2` displays **`0200012`** (with its leading zero intact!) and `M3:O3` are blank (not `0` or `-9999`).
5. Click **Run** a second time with identical inputs -> verify `rowsInserted: 0` and `rowsDeduplicated: 11`.

### Test B: Water Level (`parseWaterLevelHtml.ts` in `FloodTelemetry_WaterLevel_Staging.xlsx`)
1. Open `FloodTelemetry_WaterLevel_Staging.xlsx` -> **Automate** tab -> open **`parseWaterLevelHtml`** -> click **Run**.
2. Enter these test parameters:
   - **`rawHtml`**: Copy and paste the exact HTML of Fixture B below:
```html
<style>#normaltable1 td { text-align: center; }</style>
<script src="/_abck-telemetry.js"></script>
<div class='custyle' style='overflow: auto;'>
  <table class='normaltable-fluid' border='1' id='normaltable1'>
    <thead>
      <tr>
        <tr>
          <th rowspan='2'>Bilangan</th><th rowspan='2'>ID Stesen</th><th rowspan='2'>Nama Stesen</th><th rowspan='2'>Daerah</th>
          <th rowspan='2'>Lembangan</th><th rowspan='2'>Sub Lembangan</th><th rowspan='2'>Kemaskini Terakhir</th><th rowspan='2'>Aras Air (m)<br>(Graf)</th>
          <th colspan='4'>Tahap Nilai Ambang</th>
        </tr>
        <tr><th>Normal</th><th id='alert'>Waspada</th><th id='warning'>Amaran</th><th id='danger'>Bahaya</th></tr>
    </thead>
    <tbody>
      </tr></tr></tr>
      <tr class='item'><td data-th='No'>1</td><td data-th='Station ID'>2626401</td><td data-th='Station Name'>Sg. Muar di Kg. Awat</td><td data-th='District'>Segamat</td><td data-th='Main Basin (mm)'>Sungai Muar</td><td data-th='Sub River Basin (mm)'>Sg. Muar</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=2626003_' id='wl' target='blank'>15.18</a></td><td data-th='Normal'>18.00</td><td data-th='Alert'>16.92</td><td data-th='Warning'>17.32</td><td data-th='Danger'>17.92</td></tr>
      <tr class='item'><td data-th='No'>8</td><td data-th='Station ID'>0200012</td><td data-th='Station Name'>Sg. Muar di Jeti Kg. Tekam</td><td data-th='District'>Segamat</td><td data-th='Main Basin (mm)'>Sungai Muar</td><td data-th='Sub River Basin (mm)'>Sg. Muar</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=27251' id='wl' target='_blank'>1.94</a></td><td data-th='Normal'>2.00</td><td data-th='Alert'>2.50</td><td data-th='Warning'>3.50</td><td data-th='Danger'>4.00</td></tr>
      <tr class='item'><td data-th='No'>15</td><td data-th='Station ID'>0152637</td><td data-th='Station Name'>Sg. Sarang Buaya di Kg. Parit Tengah</td><td data-th='District'>Muar</td><td data-th='Main Basin (mm)'>Sungai Sarang Buaya</td><td data-th='Sub River Basin (mm)'>Sg. Sarang Buaya</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl' id='alert'><a href='/index.php/wl-graph/?stationid=26121' id='wl' target='_blank'>2.55</a></td><td data-th='Normal'>0.50</td><td data-th='Alert'>2.00</td><td data-th='Warning'>3.00</td><td data-th='Danger'>4.00</td></tr>
      <tr class='item'><td data-th='No'>53</td><td data-th='Station ID'>1436401</td><td data-th='Station Name'>Parit Keliling di Kg. Pasir</td><td data-th='District'>Johor Bahru</td><td data-th='Main Basin (mm)'>Sungai Skudai</td><td data-th='Sub River Basin (mm)'>Sg. Skudai</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=25929' id='wl' target='blank'>-0.72</a></td><td data-th='Normal'>-0.30</td><td data-th='Alert'>0.00</td><td data-th='Warning'>0.50</td><td data-th='Danger'>1.00</td></tr>
      <tr class='item'><td data-th='No'>60</td><td data-th='Station ID'></td><td data-th='Station Name'>Sg. Kepala Orang di Kg. Sri Jaya</td><td data-th='District'>Kota Tinggi</td><td data-th='Main Basin (mm)'>Sungai Johor</td><td data-th='Sub River Basin (mm)'>Sg. Kepala Orang</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=27226' id='wl' target='blank'>5.92</a></td><td data-th='Normal'>6.00</td><td data-th='Alert'>7.00</td><td data-th='Warning'>7.50</td><td data-th='Danger'>8.00</td></tr>
      <tr class='item'><td data-th='No'>69</td><td data-th='Station ID'>0340761WL</td><td data-th='Station Name'>Sg. Lenik di Kg. Kangkar, Chaah (F2)</td><td data-th='District'>Segamat</td><td data-th='Main Basin (mm)'>Sungai Batu Pahat</td><td data-th='Sub River Basin (mm)'>Sg. Bekok</td><td data-th='Last Update'>13/12/2026 23:00</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26963' id='wl' target='_blank'>8.71</a></td><td data-th='Normal'>11.00</td><td data-th='Alert'>12.60</td><td data-th='Warning'>12.72</td><td data-th='Danger'>13.00</td></tr>
      <tr class='item'><td data-th='No'>71</td><td data-th='Station ID'>0330061WL</td><td data-th='Station Name'>Sg. Sarang Buaya di Bt. 15, Ayer Hitam (F2)</td><td data-th='District'>Muar</td><td data-th='Main Basin (mm)'>Sungai Sarang Buaya</td><td data-th='Sub River Basin (mm)'>Sg. Sarang Buaya</td><td data-th='Last Update'>13/12/2026 23:15</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26867' id='wl' target='_blank'>3.67</a></td><td data-th='Normal'>-</td><td data-th='Alert'>-</td><td data-th='Warning'>-</td><td data-th='Danger'>-</td></tr>
      <tr class='item'><td data-th='No'>86</td><td data-th='Station ID'>0430491WL</td><td data-th='Station Name'>Sg. Siam di Kg. Sg. Siam (F2)</td><td data-th='District'>Kulai</td><td data-th='Main Basin (mm)'>Sungai Johor</td><td data-th='Sub River Basin (mm)'>Sg. Sayong</td><td data-th='Last Update'>13/12/2026 02:15</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26892' id='wl' target='_blank'>18.43</a></td><td data-th='Normal'>18.50</td><td data-th='Alert'>20.10</td><td data-th='Warning'>20.40</td><td data-th='Danger'>20.70</td></tr>
      <tr class='item'><td data-th='No'>95</td><td data-th='Station ID'>0460031WL</td><td data-th='Station Name'>Sg. Sedili Kecil di Jamb. Sedili Kecil (F2)</td><td data-th='District'>Kota Tinggi</td><td data-th='Main Basin (mm)'>Sungai Sedili Kecil</td><td data-th='Sub River Basin (mm)'>Sg. Sedili Kecil</td><td data-th='Last Update'>13/12/2026 22:45</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26962' id='wl' target='_blank'>-1.13</a></td><td data-th='Normal'>0.70</td><td data-th='Alert'>2.00</td><td data-th='Warning'>1.70</td><td data-th='Danger'>2.30</td></tr>
      <tr class='item'><td data-th='No'>98</td><td data-th='Station ID'>2430410</td><td data-th='Station Name'>Synthetic Unconfigured Zero</td><td data-th='District'>Pontian</td><td data-th='Main Basin (mm)'>Sg. Pontian</td><td data-th='Sub River Basin (mm)'>Sg. Pontian</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430410' id='wl'>2.10</a></td><td data-th='Normal'>0.00</td><td data-th='Alert'>0.00</td><td data-th='Warning'>0.00</td><td data-th='Danger'>0.00</td></tr>
      <tr class='item'><td data-th='No'>99</td><td data-th='Station ID'>2430409</td><td data-th='Station Name'>Synthetic Offline WL</td><td data-th='District'>Kota Tinggi</td><td data-th='Main Basin (mm)'>Sg. Sedili</td><td data-th='Sub River Basin (mm)'>Sg. Sedili</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430409' id='wl'>-9999.0</a></td><td data-th='Normal'>2.00</td><td data-th='Alert'>3.00</td><td data-th='Warning'>3.50</td><td data-th='Danger'>4.00</td></tr>
    </tbody>
  </table>
  </table>
</div>
<div id='Modal' class='modal fade text-center'></div>
<script>$('.modal').on('hidden.bs.modal', function () {});</script>
```
   - **`stateCode`**: `JHR`
   - **`ingestRunId`**: `test-wl-001`
   - **`rawSnapshotPath`**: `/sites/BCM-FloodTelemetry/Raw_Telemetry_Snapshots/WaterLevel/JHR/2026-12-13/test.html`
   - **`captureTimestampUtc`**: `2026-12-13T15:19:10Z`
3. Click **Run** and check the output JSON:
   - `status`: `"OK"`
   - `rowsExtracted`: `11`, `rowsParsed`: `11`, `rowsInserted`: `11`, `rowsQuarantined`: `0`, `rowsRejectedMalformed`: `0`
   - `offlineSensorCount`: `1` (`2430409`)
   - `thresholdAnomalyCount`: `4`:
     - `2626401`: `NormalOutOfOrder` (`ValidWithNormalAnomaly`)
     - `0330061WL`: `MissingThresholds` (`NoThreshold`)
     - `0460031WL`: `CriticalNonMonotonic` (`UncertainCriticalOrder`, negative level `-1.13` preserved -> `Normal` since `-1.13 < 1.70`)
     - `2430410`: `AllZeroUnconfigured` (`NoThreshold`)
   - `1436401` (`Normal: -0.30`, `Alert: 0.00`) has `thresholdAnomalyFlag: false` (valid `0.00` Alert threshold is NOT falsely flagged!)
   - `0152637` has `sourceCssStatusId: "alert"` (extracted from `<td id='alert'>` first)
   - `staleReadingCount`: `1` (`0430491WL`)
   - `missingSourceIdCount`: `1` (`WL|JHR|G:27226`, empty `StationID`)
4. Check Excel grid: verify `0200012` has its leading zero and `N5` shows `-0.72`.

### Clean Up Test Rows Using `pruneStagingOlderThan48Hours.ts`
Before moving to Guide 03, clear your 11 synthetic test rows from each workbook so live runs start clean:
1. In `FloodTelemetry_Rainfall_Staging.xlsx`, run **`pruneStagingOlderThan48Hours`** with `tableName` = `tblRainfallReadings` and `cutoffDate` = `2099-01-01`. Verify `rowsDeleted: 11`, `rowsRemaining: 0`.
2. In `FloodTelemetry_WaterLevel_Staging.xlsx`, run **`pruneStagingOlderThan48Hours`** with `tableName` = `tblWaterLevelReadings` and `cutoffDate` = `2099-01-01`. Verify `rowsDeleted: 11`, `rowsRemaining: 0`.
3. Close both Excel Online browser tabs so there are no lingering user edit sessions locking the files.
