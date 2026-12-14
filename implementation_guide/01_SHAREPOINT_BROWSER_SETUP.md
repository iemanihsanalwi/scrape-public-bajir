# Guide 01: SharePoint Browser Setup (Libraries, Lists, Indexes & Permissions)

In this guide, you will create all **3 Document Libraries** and **6 SharePoint Lists** inside `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` using only the SharePoint Online web interface.

---

## 1. CRITICAL BEGINNER WARNING — Read Before Creating Any Column

> **Watch out (Internal Column Names & `_x0020_`):**
> SharePoint permanently freezes a column's **internal name** the very first time you click **Save**. If you type a space when creating a column (for example, `Station Key`), SharePoint secretly sets its internal name to `Station_x0020_Key`. Every Power Automate OData filter, REST `_api/$batch` JSON payload, and Power BI `OData.Feed` query in this solution uses exact space-free internal names like `StationKey` and `ReadingTimestampUTC`.
> - **Rule:** ALWAYS type the **exact space-free name** from the tables below when creating the column. If you want a friendlier label with spaces for human readers, rename the column **after** you save it (we list optional display names in the last column of each table).

> **Watch out (5,000-Item List View Threshold & 20-Index Limit):**
> SharePoint blocks any query or view that scans more than **5,000 items** unless it filters on an **indexed column**, and SharePoint allows at most **20 user-created indexed columns per list**.
> - In this build, `Rainfall_Readings_Log` uses **16** indexed columns and `WaterLevel_Readings_Log` uses **17** indexed columns (leaving headroom under 20).
> - You MUST turn on indexing for `ReadingTimestampUTC`, `PruneBucketKey`, `StationKey`, `IsLatestReading`, and all other `Yes` columns in the tables **right now while the lists are empty**. Once a list grows past 5,000 rows, SharePoint will block you from adding new indexes.

### How to Create a Column and Index It in SharePoint Web UI (Same Pattern for Every List)
1. Open your list -> click the **Settings** gear (top-right) -> **List settings**.
2. Scroll to the **Columns** section -> click **Create column**. (Using classic **List settings -> Create column** guarantees you see the **Enforce unique values** and **Index this column** options cleanly in one screen!)
3. Type the **Column name** with **NO SPACES** (exact spelling from the table), pick the **Type**, configure **Decimals** or **Choices**, and set **Enforce unique values** if marked `Yes (Unique)`.
4. Click **OK** to save.
5. **To index a column:** On **List settings**, scroll to **Columns** -> click **Indexed columns** -> click **Create a new index** -> select the column in **Primary column** -> click **Create**. Repeat for every column marked `Yes` in the **Indexed?** column below. *(Note: `Title` is indexed automatically by SharePoint, or indexed when you set **Enforce unique values = Yes** on `Title` in List settings -> Columns -> click `Title`.)*

---

## 2. Create the 3 Document Libraries

Navigate to `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` -> click **Site contents** in the left navigation.

### Library A: `Raw_Telemetry_Snapshots`
1. Click **+ New** -> **Document library**.
2. **Name:** `Raw_Telemetry_Snapshots` -> **Create**.
3. Inside `Raw_Telemetry_Snapshots`, create these 4 top-level folders via **+ New** -> **Folder**:
   - `Rainfall`
   - `WaterLevel`
   - `Quarantine`
   - `ProcessedArchives`
4. Click **Settings** gear (top-right) -> **Library settings** -> **More library settings**.
5. Click **Versioning settings**:
   - **Document Version History:** Select **Create major versions** (not major and minor). Click **OK**.
6. On **Library settings**, click **Create column** for each of these 5 metadata columns, then index all 5 via **Indexed columns**:

| Step # | Column Type | Exact Name to Type FIRST | Choice Values / Settings | Required / Indexed? |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Choice | `DatasetType` | Choices (each on new line): `Rainfall`, `WaterLevel` | Yes |
| 2 | Single line of text | `StateCode` | Max characters: `255` | Yes |
| 3 | Date and Time | `CaptureDate` | Date and Time Format: **Date Only** | Yes |
| 4 | Single line of text | `IngestRunId` | Max characters: `255` | Yes |
| 5 | Choice | `ParseStatus` | Choices: `Pending`, `OK`, `OK_WITH_WARNINGS`, `WAF_BLOCKED`, `RATE_LIMITED`, `UNEXPECTED_HTML`, `SCHEMA_DRIFT`, `UPSTREAM_SERVER_ERROR`, `TIMEOUT`, `RETRY_EXHAUSTED`, `SCRIPT_ERROR` | Yes |

### Library B: `Excel_Staging_Workbooks`
1. Go to **Site contents** -> **+ New** -> **Document library**.
2. **Name:** `Excel_Staging_Workbooks` -> **Create**.
3. Inside `Excel_Staging_Workbooks`, click **+ New** -> **Folder** -> name it `Scripts` -> **Create**.

### Library C: `DropZone_Inbound`
1. Go to **Site contents** -> **+ New** -> **Document library**.
2. **Name:** `DropZone_Inbound` -> **Create**.
3. Leave it completely flat (do **not** create subfolders inside `DropZone_Inbound`).

---

## 3. Create the 6 SharePoint Lists

For each list below, go to **Site contents** -> **+ New** -> **List** -> **Blank list** -> type the exact list name -> **Create**. Then open **Settings** gear -> **List settings** to edit `Title` (if unique/indexed) and create + index every column.

### List 1: `State_Config` (5 Indexed Columns)
First click `Title` under **Columns** in **List settings**: set **Require that this column contains information** = **Yes**, and **Enforce unique values** = **Yes** -> **OK** (SharePoint automatically indexes `Title` when unique). Then create:

| Step # | Column Type in UI | Exact Name to Type FIRST | Choice Values / Settings | Required / Indexed? | Optional Display Rename AFTER Save |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *(Built-in)* | `Title` | Single line of text; Enforce unique values: **Yes** | Required, **Indexed (Unique)** | `State Code` |
| 2 | Single line of text | `StateName` | Default | No | `State Name` |
| 3 | Choice | `RegionGroup` | `Northern`, `Central`, `Southern`, `EastCoast`, `EastMalaysia` (Drop-Down) | No | `Region Group` |
| 4 | Choice | `RolloutWave` | `Wave 1`, `Wave 2`, `Wave 3` (Drop-Down) | **Indexed** | `Rollout Wave` |
| 5 | Yes/No | `IsEnabled` | Default value: **No** | **Indexed** | `Is Enabled` |
| 6 | Single line of text | `RainfallEndpointUrl` | Max length `255` | No | `Rainfall Endpoint Url` |
| 7 | Single line of text | `RainfallRefererUrl` | Max length `255` | No | `Rainfall Referer Url` |
| 8 | Single line of text | `WaterLevelEndpointUrl` | Max length `255` | No | `Water Level Endpoint Url` |
| 9 | Single line of text | `WaterLevelRefererUrl` | Max length `255` | No | `Water Level Referer Url` |
| 10 | Choice | `CircuitBreakerState` | `Closed`, `Open`, `HalfOpen` (Default: `Closed`) | **Indexed** | `Circuit Breaker State` |
| 11 | Date and Time | `CircuitBreakerOpenedAtUtc` | Format: **Date & Time** | **Indexed** | `Circuit Breaker Opened At Utc` |
| 12 | Number | `ConsecutiveFailures` | Number of decimal places: `0`; Default: `0` | No | `Consecutive Failures` |
| 13 | Date and Time | `LastSuccessUtc` | Format: **Date & Time** | No | `Last Success Utc` |

### List 2: `Stations_Master` (10 Indexed Columns)
Edit `Title` first: **Require information = Yes**, **Enforce unique values = Yes** -> **OK**. Then create:

| Step # | Column Type in UI | Exact Name to Type FIRST | Choice Values / Settings | Required / Indexed? | Optional Display Rename AFTER Save |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *(Built-in)* | `Title` | Enforce unique values: **Yes** | Required, **Indexed (Unique)** | `Canonical Station Key` |
| 2 | Single line of text | `StationID` | Default | **Indexed** | `Station ID` |
| 3 | Choice | `DatasetType` | `Rainfall`, `WaterLevel` | **Indexed** | `Dataset Type` |
| 4 | Single line of text | `GraphStationKey` | Default | **Indexed** | `Graph Station Key` |
| 5 | Single line of text | `GraphStationKeyRaw` | Default | No | `Graph Station Key Raw` |
| 6 | Single line of text | `CoLocatedSiteKey` | Default | **Indexed** | `Co-Located Site Key` |
| 7 | Choice | `IdentityResolutionStatus` | `Resolved`, `CollisionDisambiguatedByGraph`, `MissingSourceId_GraphFallback`, `SourceIdOnly_NoGraphKey` | **Indexed** | `Identity Resolution Status` |
| 8 | Single line of text | `StateCode` | Default | **Indexed** | `State Code` |
| 9 | Single line of text | `StationName` | Default | No | `Station Name` |
| 10 | Single line of text | `District` | Default | **Indexed** | `District` |
| 11 | Single line of text | `MainBasin` | Default | No | `Main Basin` |
| 12 | Single line of text | `SubBasin` | Default | No | `Sub Basin` |
| 13 | Number | `NormalLevelM` | Decimal places: `2` | No | `Normal Level (m)` |
| 14 | Number | `AlertLevelM` | Decimal places: `2` | No | `Alert Level (m)` |
| 15 | Number | `WarningLevelM` | Decimal places: `2` | No | `Warning Level (m)` |
| 16 | Number | `DangerLevelM` | Decimal places: `2` | No | `Danger Level (m)` |
| 17 | Yes/No | `ThresholdAnomalyFlag` | Default: **No** | No | `Threshold Anomaly Flag` |
| 18 | Choice | `ThresholdAnomalyType` | `None`, `MissingThresholds`, `AllZeroUnconfigured`, `NormalOutOfOrder`, `CriticalNonMonotonic` | No | `Threshold Anomaly Type` |
| 19 | Single line of text | `NearbyBranchCode` | Default | **Indexed** | `Nearby Branch Code` |
| 20 | Single line of text | `NearbyBranchName` | Default | No | `Nearby Branch Name` |
| 21 | Choice | `BranchCriticality` | `Tier1-HQ/DC`, `Tier2-CashHub`, `Tier3-RetailBranch`, `None` (Default: `None`) | **Indexed** | `Branch Criticality` |
| 22 | Single line of text | `LastReadingTimestampISO` | Default | No | `Last Reading Timestamp ISO` |
| 23 | Yes/No | `IsActiveSensor` | Default: **Yes** | No | `Is Active Sensor` |

### List 3: `Rainfall_Readings_Log` (16 Indexed Columns — Max 20)
Edit `Title` first: **Require information = Yes**, **Enforce unique values = Yes** -> **OK**. Then create:

| Step # | Column Type in UI | Exact Name to Type FIRST | Choice Values / Settings | Required / Indexed? | Optional Display Rename AFTER Save |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *(Built-in)* | `Title` | Enforce unique values: **Yes** | Required, **Indexed (Unique)** | `Composite Key` |
| 2 | Single line of text | `StationKey` | Default | **Indexed** | `Station Key` |
| 3 | Single line of text | `StationID` | Default | **Indexed** | `Station ID` |
| 4 | Single line of text | `GraphStationKey` | Default | **Indexed** | `Graph Station Key` |
| 5 | Single line of text | `SourceGraphIdRaw` | Default | No | `Source Graph Id Raw` |
| 6 | Choice | `IdentityResolutionStatus` | `Resolved`, `CollisionDisambiguatedByGraph`, `MissingSourceId_GraphFallback`, `SourceIdOnly_NoGraphKey` | **Indexed** | `Identity Resolution Status` |
| 7 | Single line of text | `StateCode` | Default | **Indexed** | `State Code` |
| 8 | Single line of text | `StationName` | Default | No | `Station Name` |
| 9 | Single line of text | `District` | Default | **Indexed** | `District` |
| 10 | Single line of text | `ReadingTimestampISO` | Default | No | `Reading Timestamp ISO` |
| 11 | Date and Time | `ReadingTimestampUTC` | Format: **Date & Time** | **Indexed** | `Reading Timestamp UTC` |
| 12 | Single line of text | `PartitionDate` | Default | **Indexed** | `Partition Date` |
| 13 | Single line of text | `StatePartitionKey` | Default | **Indexed** | `State Partition Key` |
| 14 | Single line of text | `PruneBucketKey` | Default | **Indexed** | `Prune Bucket Key` |
| 15 | Single line of text | `DailyDatesCsv` | Default | No | `Daily Dates Csv` |
| 16 | Number | `RainT6Mm` | Decimal places: `2` | No | `Rain T-6 (mm)` |
| 17 | Number | `RainT5Mm` | Decimal places: `2` | No | `Rain T-5 (mm)` |
| 18 | Number | `RainT4Mm` | Decimal places: `2` | No | `Rain T-4 (mm)` |
| 19 | Number | `RainT3Mm` | Decimal places: `2` | No | `Rain T-3 (mm)` |
| 20 | Number | `RainT2Mm` | Decimal places: `2` | No | `Rain T-2 (mm)` |
| 21 | Number | `RainT1Mm` | Decimal places: `2` | No | `Rain T-1 (mm)` |
| 22 | Number | `RainMidnightMm` | Decimal places: `2` | No | `Rain Midnight (mm)` |
| 23 | Number | `Rain1HrMm` | Decimal places: `2` | No | `Rain 1Hr (mm)` |
| 24 | Choice | `RainfallSeverity` | `None`, `Light`, `Moderate`, `Heavy`, `VeryHeavy`, `Unavailable`, `Offline` | **Indexed** | `Rainfall Severity` |
| 25 | Choice | `DataQualityStatus` | `Complete`, `PartialHistoricalMissing`, `CurrentMetricMissing`, `Offline` | **Indexed** | `Data Quality Status` |
| 26 | Yes/No | `HasPartialSensorFailure` | Default: **No** | No | `Has Partial Sensor Failure` |
| 27 | Number | `HistoricalValidDaysCount` | Decimal places: `0` | No | `Historical Valid Days` |
| 28 | Yes/No | `IsOfflineSensor` | Default: **No** | **Indexed** | `Is Offline Sensor` |
| 29 | Yes/No | `IsStaleReading` | Default: **No** | **Indexed** | `Is Stale Reading` |
| 30 | Number | `ReadingAgeMinutes` | Decimal places: `0` | No | `Reading Age (Min)` |
| 31 | Number | `IsLatestReading` | Decimal places: `0`; Default: `1` | **Indexed** | `Is Latest Reading` |
| 32 | Single line of text | `IngestRunId` | Default | No | `Ingest Run Id` |
| 33 | Single line of text | `RawSnapshotPath` | Default | No | `Raw Snapshot Path` |

### List 4: `WaterLevel_Readings_Log` (17 Indexed Columns — Max 20)
Edit `Title` first: **Require information = Yes**, **Enforce unique values = Yes** -> **OK**. Then create:

| Step # | Column Type in UI | Exact Name to Type FIRST | Choice Values / Settings | Required / Indexed? | Optional Display Rename AFTER Save |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *(Built-in)* | `Title` | Enforce unique values: **Yes** | Required, **Indexed (Unique)** | `Composite Key` |
| 2 | Single line of text | `StationKey` | Default | **Indexed** | `Station Key` |
| 3 | Single line of text | `StationID` | Default | **Indexed** | `Station ID` |
| 4 | Single line of text | `GraphStationKey` | Default | **Indexed** | `Graph Station Key` |
| 5 | Single line of text | `SourceGraphIdRaw` | Default | No | `Source Graph Id Raw` |
| 6 | Choice | `IdentityResolutionStatus` | `Resolved`, `CollisionDisambiguatedByGraph`, `MissingSourceId_GraphFallback`, `SourceIdOnly_NoGraphKey` | **Indexed** | `Identity Resolution Status` |
| 7 | Single line of text | `StateCode` | Default | **Indexed** | `State Code` |
| 8 | Single line of text | `StationName` | Default | No | `Station Name` |
| 9 | Single line of text | `District` | Default | **Indexed** | `District` |
| 10 | Single line of text | `MainBasin` | Default | **Indexed** | `Main Basin` |
| 11 | Single line of text | `SubBasin` | Default | No | `Sub Basin` |
| 12 | Single line of text | `ReadingTimestampISO` | Default | No | `Reading Timestamp ISO` |
| 13 | Date and Time | `ReadingTimestampUTC` | Format: **Date & Time** | **Indexed** | `Reading Timestamp UTC` |
| 14 | Single line of text | `PartitionDate` | Default | **Indexed** | `Partition Date` |
| 15 | Single line of text | `StatePartitionKey` | Default | **Indexed** | `State Partition Key` |
| 16 | Single line of text | `PruneBucketKey` | Default | **Indexed** | `Prune Bucket Key` |
| 17 | Number | `WaterLevelM` | Decimal places: `2` | No | `Water Level (m)` |
| 18 | Number | `NormalM` | Decimal places: `2` | No | `Normal (m)` |
| 19 | Number | `AlertM` | Decimal places: `2` | No | `Alert (m)` |
| 20 | Number | `WarningM` | Decimal places: `2` | No | `Warning (m)` |
| 21 | Number | `DangerM` | Decimal places: `2` | No | `Danger (m)` |
| 22 | Choice | `AlertStatus` | `Danger`, `Warning`, `Alert`, `Normal`, `ThresholdUncertain`, `NoThreshold`, `Offline` | **Indexed** | `Alert Status` |
| 23 | Number | `DistanceToDangerM` | Decimal places: `2` | No | `Distance To Danger (m)` |
| 24 | Single line of text | `SourceCssStatusId` | Default | No | `Source Css Status Id` |
| 25 | Yes/No | `ThresholdAnomalyFlag` | Default: **No** | **Indexed** | `Threshold Anomaly Flag` |
| 26 | Choice | `ThresholdAnomalyType` | `None`, `MissingThresholds`, `AllZeroUnconfigured`, `NormalOutOfOrder`, `CriticalNonMonotonic` | No | `Threshold Anomaly Type` |
| 27 | Choice | `ThresholdValidationStatus` | `Valid`, `ValidWithNormalAnomaly`, `UncertainCriticalOrder`, `Unavailable` | No | `Threshold Validation Status` |
| 28 | Yes/No | `IsOfflineSensor` | Default: **No** | **Indexed** | `Is Offline Sensor` |
| 29 | Yes/No | `IsStaleReading` | Default: **No** | **Indexed** | `Is Stale Reading` |
| 30 | Number | `ReadingAgeMinutes` | Decimal places: `0` | No | `Reading Age (Min)` |
| 31 | Number | `IsLatestReading` | Decimal places: `0`; Default: `1` | **Indexed** | `Is Latest Reading` |
| 32 | Single line of text | `IngestRunId` | Default | No | `Ingest Run Id` |
| 33 | Single line of text | `RawSnapshotPath` | Default | No | `Raw Snapshot Path` |

### List 5: `Alert_Review_Queue` (9 Indexed Columns)
Edit `Title` first: **Require information = Yes**, **Enforce unique values = Yes** -> **OK**. Then create:

| Step # | Column Type in UI | Exact Name to Type FIRST | Choice Values / Settings | Required / Indexed? | Optional Display Rename AFTER Save |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *(Built-in)* | `Title` | Enforce unique values: **Yes** | Required, **Indexed (Unique)** | `Alert Dedup Key` |
| 2 | Single line of text | `AlertActiveKey` | Default | **Indexed** | `Alert Active Key` |
| 3 | Single line of text | `StationKey` | Default | **Indexed** | `Station Key` |
| 4 | Choice | `DatasetType` | `WaterLevel`, `Rainfall` | No | `Dataset Type` |
| 5 | Single line of text | `StateCode` | Default | **Indexed** | `State Code` |
| 6 | Single line of text | `StationID` | Default | **Indexed** | `Station ID` |
| 7 | Single line of text | `GraphStationKey` | Default | No | `Graph Station Key` |
| 8 | Choice | `IdentityResolutionStatus` | `Resolved`, `CollisionDisambiguatedByGraph`, `SourceIdOnly_NoGraphKey` | No | `Identity Resolution Status` |
| 9 | Single line of text | `StationName` | Default | No | `Station Name` |
| 10 | Single line of text | `MainBasin` | Default | No | `Main Basin` |
| 11 | Single line of text | `NearbyBranchCode` | Default | **Indexed** | `Nearby Branch Code` |
| 12 | Choice | `Severity` | `Danger`, `Warning`, `VeryHeavyRain`, `HeavyRain` | **Indexed** | `Severity` |
| 13 | Number | `MeasuredValue` | Decimal places: `2` | No | `Measured Value` |
| 14 | Number | `DangerThresholdM` | Decimal places: `2` | No | `Danger Threshold (m)` |
| 15 | Choice | `ThresholdAnomalyType` | `None`, `MissingThresholds`, `AllZeroUnconfigured`, `NormalOutOfOrder`, `CriticalNonMonotonic` | No | `Threshold Anomaly Type` |
| 16 | Number | `CoLocatedRain1HrMm` | Decimal places: `2` | No | `Co-Located Rain 1Hr (mm)` |
| 17 | Single line of text | `PartitionDate` | Default | **Indexed** | `Partition Date` |
| 18 | Choice | `ReviewStatus` | `PendingReview`, `Approved-Escalated`, `Verified-FalsePositive`, `Mitigated-Closed` (Default: `PendingReview`) | **Indexed** | `Review Status` |
| 19 | Date and Time | `LastNotifiedUtc` | Format: **Date & Time** | No | `Last Notified Utc` |
| 20 | Single line of text | `LastUpdatedISO` | Default | No | `Last Updated ISO` |
| 21 | Number | `AnalystRiskScore` | Decimal places: `0` | No | `Analyst Risk Score` |
| 22 | Multiple lines of text | `AnalystComments` | Plain text | No | `Analyst Comments` |
| 23 | Person or Group | `ReviewedBy` | Allow selection of: **People only** | No | `Reviewed By` |
| 24 | Date and Time | `ReviewedAtUtc` | Format: **Date & Time** | No | `Reviewed At Utc` |
| 25 | Single line of text | `RawSnapshotPath` | Default | No | `Raw Snapshot Path` |

### List 6: `Pipeline_Audit_Log` (5 Indexed Columns)
Edit `Title` first: **Require information = Yes** (do NOT enforce unique values on `Pipeline_Audit_Log.Title` because retry runs may log multiple events, and still add `Title` to **Indexed columns**). Then create:

| Step # | Column Type in UI | Exact Name to Type FIRST | Choice Values / Settings | Required / Indexed? | Optional Display Rename AFTER Save |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | *(Built-in)* | `Title` | Require info: **Yes** | Required, **Indexed** | `Run State Key` |
| 2 | Single line of text | `IngestRunId` | Default | No | `Ingest Run Id` |
| 3 | Choice | `DatasetType` | `Rainfall`, `WaterLevel` | **Indexed** | `Dataset Type` |
| 4 | Single line of text | `StateCode` | Default | **Indexed** | `State Code` |
| 5 | Single line of text | `PartitionDate` | Default | **Indexed** | `Partition Date` |
| 6 | Choice | `IngestionOption` | `OptionA_PowerBI`, `OptionB_HTTP`, `OptionC_DropZone` | No | `Ingestion Option` |
| 7 | Number | `HttpStatusCode` | Decimal places: `0` | No | `Http Status Code` |
| 8 | Choice | `ExecutionStatus` | `OK`, `OK_WITH_WARNINGS`, `WAF_BLOCKED`, `RATE_LIMITED`, `UNEXPECTED_HTML`, `SCHEMA_DRIFT`, `UPSTREAM_SERVER_ERROR`, `TIMEOUT`, `RETRY_EXHAUSTED`, `SCRIPT_ERROR` | **Indexed** | `Execution Status` |
| 9 | Number | `RowsExtracted` | Decimal places: `0` | No | `Rows Extracted` |
| 10 | Number | `RowsParsed` | Decimal places: `0` | No | `Rows Parsed` |
| 11 | Number | `RowsInserted` | Decimal places: `0` | No | `Rows Inserted` |
| 12 | Number | `RowsDeduplicated` | Decimal places: `0` | No | `Rows Deduplicated` |
| 13 | Number | `RowsQuarantined` | Decimal places: `0` | No | `Rows Quarantined` |
| 14 | Number | `RowsRejectedMalformed` | Decimal places: `0` | No | `Rows Rejected Malformed` |
| 15 | Number | `OfflineSensorCount` | Decimal places: `0` | No | `Offline Sensor Count` |
| 16 | Number | `PartialSensorFailureCount` | Decimal places: `0` | No | `Partial Sensor Failure Count` |
| 17 | Number | `ThresholdAnomalyCount` | Decimal places: `0` | No | `Threshold Anomaly Count` |
| 18 | Number | `StaleReadingCount` | Decimal places: `0` | No | `Stale Reading Count` |
| 19 | Number | `IdentityCollisionCount` | Decimal places: `0` | No | `Identity Collision Count` |
| 20 | Number | `MissingSourceIdCount` | Decimal places: `0` | No | `Missing Source Id Count` |
| 21 | Number | `AlertTriggerCount` | Decimal places: `0` | No | `Alert Trigger Count` |
| 22 | Single line of text | `RawSnapshotPath` | Default | No | `Raw Snapshot Path` |
| 23 | Multiple lines of text | `RejectionSummary` | Plain text | No | `Rejection Summary` |
| 24 | Multiple lines of text | `ErrorDetail` | Plain text | No | `Error Detail` |

### Lock Default UI Views Against the 5,000-Item LVT
In **List settings -> Views -> All Items** for `Rainfall_Readings_Log` and `WaterLevel_Readings_Log`:
1. Scroll to **Filter** -> select **Show items only when the following is true**.
2. Set `IsLatestReading` **is equal to** `1` (or `PartitionDate` **is equal to** `[Today]`).
3. Ensure **Sort** is blank or uses **ID** (never sort or group by an unindexed column). Click **OK**.

---

## 4. Pre-Seed All 16 States in `State_Config`

1. Open the `State_Config` list -> click **Edit in grid view** on the command bar.
2. Add all 16 rows below. Set `IsEnabled = Yes` **ONLY for `JHR`** (for our initial smoke test) and `IsEnabled = No` for the other 15 states. Set `CircuitBreakerState = Closed` and `ConsecutiveFailures = 0` for all 16 rows.
3. Click **Exit grid view** when finished.

| `Title` | `StateName` | `RegionGroup` | `RolloutWave` | `IsEnabled` | `RainfallEndpointUrl` | `RainfallRefererUrl` | `WaterLevelEndpointUrl` | `WaterLevelRefererUrl` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `PLS` | Perlis | `Northern` | `Wave 3` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PLS&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PLS&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PLS&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PLS&type=NEGERI` |
| `KDH` | Kedah | `Northern` | `Wave 3` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=KDH&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=KDH&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=KDH&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=KDH&type=NEGERI` |
| `PNG` | Pulau Pinang | `Northern` | `Wave 3` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PNG&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PNG&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PNG&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PNG&type=NEGERI` |
| `PRK` | Perak | `Northern` | `Wave 2` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PRK&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PRK&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PRK&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PRK&type=NEGERI` |
| `SEL` | Selangor | `Central` | `Wave 2` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=SEL&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=SEL&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=SEL&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=SEL&type=NEGERI` |
| `WLH` | Wilayah Persekutuan Kuala Lumpur | `Central` | `Wave 2` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=WLH&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=WLH&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=WLH&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=WLH&type=NEGERI` |
| `PTJ` | Wilayah Persekutuan Putrajaya | `Central` | `Wave 2` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PTJ&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PTJ&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PTJ&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PTJ&type=NEGERI` |
| `NSN` | Negeri Sembilan | `Southern` | `Wave 2` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=NSN&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=NSN&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=NSN&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=NSN&type=NEGERI` |
| `MLK` | Melaka | `Southern` | `Wave 2` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=MLK&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=MLK&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=MLK&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=MLK&type=NEGERI` |
| `JHR` | Johor | `Southern` | `Wave 1` | **`Yes`** | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=JHR&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=JHR&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=JHR&type=NEGERI` |
| `PHG` | Pahang | `EastCoast` | `Wave 1` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PHG&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PHG&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PHG&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PHG&type=NEGERI` |
| `TRG` | Terengganu | `EastCoast` | `Wave 1` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=TRG&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=TRG&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=TRG&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=TRG&type=NEGERI` |
| `KEL` | Kelantan | `EastCoast` | `Wave 1` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=KEL&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=KEL&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=KEL&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=KEL&type=NEGERI` |
| `SRK` | Sarawak | `EastMalaysia` | `Wave 3` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=SRK&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=SRK&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=SRK&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=SRK&type=NEGERI` |
| `SAB` | Sabah | `EastMalaysia` | `Wave 3` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=SAB&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=SAB&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=SAB&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=SAB&type=NEGERI` |
| `WLP` | Wilayah Persekutuan Labuan | `EastMalaysia` | `Wave 3` | `No` | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=WLP&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=WLP&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=WLP&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=WLP&type=NEGERI` |

---

## 5. Permissions & Purview Retention (Browser Steps)

### Step 5A: Lock `Raw_Telemetry_Snapshots` (`Contribute-NoDelete` + Purview `BCM-Telemetry-Immutable-1Yr`)
1. Open `Raw_Telemetry_Snapshots` -> **Settings** gear -> **Library settings** -> **More library settings**.
2. Click **Permissions for this document library** -> **Stop Inheriting Permissions** -> **OK**.
3. Remove `SG-FloodTel-ServiceAccounts` if it has standard Edit/Contribute, then click **Grant Permissions**:
   - Invite `SG-FloodTel-ServiceAccounts` -> click **SHOW OPTIONS** -> select permission level **`Contribute-NoDelete`** -> **Share**.
   - Ensure `SG-FloodTel-BCM-Analysts` and `SG-FloodTel-ExecReadOnly` have **Read** only, and `SG-FloodTel-Admins` has **Full Control**.
4. Return to **Library settings** -> **Apply label to items in this list or library** -> select Purview label **`BCM-Telemetry-Immutable-1Yr`** -> **Save**.

### Step 5B: Configure `DropZone_Inbound` & Other Lists
1. Open `DropZone_Inbound` -> **Library settings** -> **More library settings** -> **Permissions for this document library** -> **Stop Inheriting Permissions**.
2. Grant **`Contribute`** (standard Contribute, WITH delete) to `SG-FloodTel-ServiceAccounts` and `SG-FloodTel-BCM-Analysts`, and **Read** to `SG-FloodTel-ExecReadOnly`.

> **Watch out:** **DO NOT apply any Purview retention label to `DropZone_Inbound`!** `FL1C_DropZone_AutoIngest` must immediately **delete** uploaded HTML files after copying them to `Raw_Telemetry_Snapshots`. If a Purview retention lock is applied to `DropZone_Inbound`, `FL1C`'s `Delete file` step will fail with a retention error and re-trigger loops can occur.

3. Configure permissions on `Excel_Staging_Workbooks` and the 6 Lists:
   - `SG-FloodTel-ServiceAccounts`: **Contribute** on `Excel_Staging_Workbooks` and all 6 Lists.
   - `SG-FloodTel-BCM-Analysts`: **Contribute** on `Alert_Review_Queue`; **Read** on `Excel_Staging_Workbooks` and the other 5 Lists.
   - `SG-FloodTel-ExecReadOnly`: **Read** only.

---

## 6. Self-Check Verification (Before Moving to Guide 02)

1. **Internal Column Name Check:** Open **List settings** on `WaterLevel_Readings_Log` and hover or click `ReadingTimestampUTC`, `StationKey`, `IsLatestReading`, and `PruneBucketKey`. Look at the end of your browser's URL bar:
   - Good: `...FldEdit.aspx?List=...&Field=ReadingTimestampUTC`
   - Bad: `...&Field=ReadingTimestamp_x0020_UTC` (if you see `_x0020_`, delete that column and recreate it with zero spaces!).
2. **Indexed Column Count Check:** Click **Indexed columns** on each of the 6 lists and verify the exact counts match:
   - `State_Config`: `5` (of 20 max)
   - `Stations_Master`: `10` (of 20 max)
   - `Rainfall_Readings_Log`: `16` (of 20 max)
   - `WaterLevel_Readings_Log`: `17` (of 20 max)
   - `Alert_Review_Queue`: `9` (of 20 max)
   - `Pipeline_Audit_Log`: `5` (of 20 max)
3. **State Pre-Seed Check:** Open `State_Config` and confirm there are `16` items and only `JHR` has `IsEnabled = Yes`.
