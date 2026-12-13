# Data Model, Storage Hierarchy & 16-State Seed Configuration

**SharePoint Site:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry`  
**Site Sensitivity Label:** `Internal-Operational-Banking`  
**LVT Guardrail:** Max 5,000 items per SharePoint query/view; max 20 indexed columns per list; rolling 7-day active log window.

---

## 1. SharePoint Document Libraries

### Library A: `Raw_Telemetry_Snapshots` (Purview Immutable)
- **Versioning:** Major versions only (immutable append-only naming guarantees 1 file per capture).
- **Purview Retention:** `BCM-Telemetry-Immutable-1Yr` (365-day immutable retention lock).
- **Permission:** `SG-FloodTel-ServiceAccounts` assigned custom `Contribute-NoDelete`.
- **Indexed Columns:** `DatasetType` (Choice), `StateCode` (Text), `CaptureDate` (Date), `IngestRunId` (Text), `ParseStatus` (Choice).

```text
Raw_Telemetry_Snapshots/
├── Rainfall/
│   └── {STATE_CODE}/                    # e.g., JHR, PHG, SEL (all 16 states)
│       └── {YYYY-MM-DD}/                # e.g., 2026-12-12
│           └── Rainfall_{STATE_CODE}_{YYYYMMDD}T{HHmmss}Z_{IngestRunId}.html
├── WaterLevel/
│   └── {STATE_CODE}/
│       └── {YYYY-MM-DD}/
│           └── WaterLevel_{STATE_CODE}_{YYYYMMDD}T{HHmmss}Z_{IngestRunId}.html
├── Quarantine/                          # Immutable Akamai WAF / schema drift evidence (Flow 4)
│   └── {YYYY-MM-DD}/
│       └── WAF_{DatasetType}_{STATE_CODE}_{YYYYMMDD}T{HHmmss}Z_{IngestRunId}.html
└── ProcessedArchives/                   # Monthly JSON/CSV audit summaries (Flow 5)
    └── {YYYY-MM}/
```

### Library B: `Excel_Staging_Workbooks` (48-Hour Deduplication Buffer)
- **Purpose:** Houses the two dedicated Excel Online staging workbooks and Office Scripts (isolated from `Raw_Telemetry_Snapshots` so write locks never touch immutable raw evidence).
- **Workbooks:**
  1. `FloodTelemetry_Rainfall_Staging.xlsx` -> Worksheet `Rainfall_Staging` -> Table `tblRainfallReadings`
  2. `FloodTelemetry_WaterLevel_Staging.xlsx` -> Worksheet `WaterLevel_Staging` -> Table `tblWaterLevelReadings`
- **48-Hour Retention & Payload Budget:** Excel is strictly a 48-hour parse and deduplication buffer (not an archive). At 48 hours (`~48k` rows max per workbook), reading only Column 0 (`CompositeKey`) yields `~1.7 MB` (safely below the **5 MB** Office Scripts limit and **25 MB** Excel Online workbook limit). Flow 5 invokes `pruneStagingOlderThan48Hours.ts` every 12 hours (`02:15` & `14:15` MYT) in parallel across `CR_Excel_RF_Tel` and `CR_Excel_WL_Tel`.

### Library C: `DropZone_Inbound` (Non-Immutable Option C Drop-Zone)
- **Purpose:** Dedicated flat root document library for Option C fallback and manual uploads. Synced via OneDrive shortcut on BCM duty workstations.
- **Purview Retention:** **None** (no retention lock) so `FL1C_DropZone_AutoIngest` can delete transient uploads immediately after archiving byte-exact HTML into immutable `Raw_Telemetry_Snapshots`.
- **Analyst Experience:** Zero subfolders and zero renaming required. Duty officers save any state page (`Ctrl+S`) and drop the `.html` file straight into the root of `DropZone_Inbound`.

---

## 2. SharePoint Lists Schema

### List 1: `State_Config` (16 Rows — Pre-Seeded)
*Indexed Columns (5 of 20 max): `Title` (StateCode), `RolloutWave`, `IsEnabled`, `CircuitBreakerState`, `CircuitBreakerOpenedAtUtc`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | Official 3-letter state code (`PLS`..`WLP`) |
| `StateName` | Single line of text | No | Official state or Federal Territory name |
| `RegionGroup` | Choice | No | `Northern`, `Central`, `Southern`, `EastCoast`, `EastMalaysia` |
| `RolloutWave` | Choice | Yes | `Wave 1`, `Wave 2`, `Wave 3` |
| `IsEnabled` | Yes/No | Yes | Indexed filter for Flow 1 (`Yes`/`No`; initially `No` except Wave 1) |
| `RainfallEndpointUrl` | Single line of text | No | Exact canonical Rainfall URL |
| `RainfallRefererUrl` | Single line of text | No | Exact `data-hujan` Referer URL |
| `WaterLevelEndpointUrl` | Single line of text | No | Exact canonical Water Level URL |
| `WaterLevelRefererUrl` | Single line of text | No | Exact `data-paras-air` Referer URL |
| `CircuitBreakerState` | Choice | Yes | `Closed`, `Open`, `HalfOpen` |
| `CircuitBreakerOpenedAtUtc` | Date and Time | Yes | Timestamp when `Open` tripped; enables 2-hour auto-recovery to `HalfOpen` |
| `ConsecutiveFailures` | Number (0 decimals) | No | Reset to `0` on `OK`; trips `Open` at `3` |
| `LastSuccessUtc` | Date and Time | No | Updated by `FL2A`/`FL2B` on `status = 'OK'` |

#### Complete 16-State Pre-Seed Table (Zero Placeholders)

| `Title` | `StateName` | `RegionGroup` | `RolloutWave` | `RainfallEndpointUrl` | `RainfallRefererUrl` | `WaterLevelEndpointUrl` | `WaterLevelRefererUrl` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `PLS` | Perlis | Northern | Wave 3 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PLS&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PLS&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PLS&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PLS&type=NEGERI` |
| `KDH` | Kedah | Northern | Wave 3 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=KDH&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=KDH&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=KDH&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=KDH&type=NEGERI` |
| `PNG` | Pulau Pinang | Northern | Wave 3 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PNG&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PNG&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PNG&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PNG&type=NEGERI` |
| `PRK` | Perak | Northern | Wave 2 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PRK&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PRK&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PRK&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PRK&type=NEGERI` |
| `SEL` | Selangor | Central | Wave 2 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=SEL&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=SEL&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=SEL&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=SEL&type=NEGERI` |
| `WLH` | Wilayah Persekutuan Kuala Lumpur | Central | Wave 2 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=WLH&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=WLH&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=WLH&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=WLH&type=NEGERI` |
| `PTJ` | Wilayah Persekutuan Putrajaya | Central | Wave 2 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PTJ&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PTJ&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PTJ&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PTJ&type=NEGERI` |
| `NSN` | Negeri Sembilan | Southern | Wave 2 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=NSN&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=NSN&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=NSN&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=NSN&type=NEGERI` |
| `MLK` | Melaka | Southern | Wave 2 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=MLK&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=MLK&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=MLK&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=MLK&type=NEGERI` |
| `JHR` | Johor | Southern | Wave 1 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=JHR&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=JHR&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=JHR&type=NEGERI` |
| `PHG` | Pahang | EastCoast | Wave 1 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=PHG&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=PHG&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=PHG&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=PHG&type=NEGERI` |
| `TRG` | Terengganu | EastCoast | Wave 1 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=TRG&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=TRG&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=TRG&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=TRG&type=NEGERI` |
| `KEL` | Kelantan | EastCoast | Wave 1 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=KEL&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=KEL&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=KEL&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=KEL&type=NEGERI` |
| `SRK` | Sarawak | EastMalaysia | Wave 3 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=SRK&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=SRK&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=SRK&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=SRK&type=NEGERI` |
| `SAB` | Sabah | EastMalaysia | Wave 3 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=SAB&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=SAB&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=SAB&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=SAB&type=NEGERI` |
| `WLP` | Wilayah Persekutuan Labuan | EastMalaysia | Wave 3 | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=WLP&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=WLP&type=NEGERI` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=WLP&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=WLP&type=NEGERI` |

---

### List 2: `Stations_Master`
*Purpose: Authoritative station directory linking co-located Rainfall and Water Level sensors via `GraphStationKey`, `FL1C` state lookup, and corporate bank branches.*  
*Indexed Columns (8 of 20 max): `Title` (StationKey), `StationID`, `GraphStationKey`, `StateCode`, `DatasetType`, `District`, `NearbyBranchCode`, `BranchCriticality`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `StationKey` = `{RF|WL}_{StationID}` e.g. `WL_0200012` or `RF_2626003` |
| `StationID` | Single line of text | Yes | Preserved text ID (`0200012`, `2626401`, `2626003`, `2430002`); primary key for `FL1C` state resolver |
| `DatasetType` | Choice | Yes | `Rainfall` or `WaterLevel` |
| `GraphStationKey` | Single line of text | Yes | Normalized `stationid` param stripped of trailing `_` (e.g. `2626003`) |
| `GraphStationKeyRaw` | Single line of text | No | Exact raw param from `href` (e.g. `2626003_`) for audit traceability |
| `StateCode` | Single line of text | Yes | Foreign key to `State_Config.Title` |
| `StationName` | Single line of text | No | Normalized station name |
| `District` | Single line of text | Yes | `Daerah` |
| `MainBasin` | Single line of text | No | `Lembangan` (Water Level; `N/A` for Rainfall) |
| `SubBasin` | Single line of text | No | `Sub Lembangan` (Water Level) |
| `NormalLevelM` | Number (2 decimals) | No | Reference threshold (may be `<= 0` m MSL on coastal/tidal stations) |
| `AlertLevelM` | Number (2 decimals) | No | `Waspada` threshold |
| `WarningLevelM` | Number (2 decimals) | No | `Amaran` threshold |
| `DangerLevelM` | Number (2 decimals) | No | `Bahaya` threshold |
| `ThresholdAnomalyFlag` | Yes/No | No | `Yes` when critical thresholds `<= 0` or sequence is non-monotonic (`2626401`, `2430410`) |
| `NearbyBranchCode` | Single line of text | Yes | Corporate bank branch / vault / DC code (pre-mapped by BCM team) |
| `NearbyBranchName` | Single line of text | No | Human-readable facility name |
| `BranchCriticality` | Choice | Yes | `Tier1-HQ/DC`, `Tier2-CashHub`, `Tier3-RetailBranch`, `None` |
| `LastReadingTimestampISO` | Single line of text | No | Latest ISO 8601 `+08:00` reading observed |
| `IsActiveSensor` | Yes/No | No | `No` if offline sentinel `-9999.0` persists |

---

### List 3: `Rainfall_Readings_Log`
*Indexed Columns (11 of 20 max): `Title` (CompositeKey), `StationID`, `GraphStationKey`, `StateCode`, `District`, `PartitionDate`, `StatePartitionKey`, `PruneBucketKey`, `IsLatestReading`, `RainfallSeverity`, `IsOfflineSensor`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `CompositeKey` = `{StationID}\|{ReadingTimestampISO}` |
| `StationID` | Single line of text | Yes | Strictly text (`0200012`, `2430002`, `2626003`) |
| `GraphStationKey` | Single line of text | Yes | Normalized key (`2626003`) |
| `StateCode` | Single line of text | Yes | `PLS`..`WLP` |
| `StationName` | Single line of text | No | Station name |
| `District` | Single line of text | Yes | `Daerah` |
| `ReadingTimestampISO` | Single line of text | No | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `ReadingTimestampUTC` | Date and Time | No | Parsed UTC equivalent for Power BI Incremental Refresh |
| `PartitionDate` | Single line of text | Yes | `YYYY-MM-DD` (MYT) |
| `StatePartitionKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}` e.g. `JHR_2026-12-12` |
| `PruneBucketKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}_B{0..5}` (4-hour bucket for `<= 2,400` LVT-safe Flow 5 prune) |
| `DailyDatesCsv` | Single line of text | No | 6 dynamic ISO dates (`T-6..T-1`) extracted from table headers |
| `RainT6Mm` .. `RainT1Mm` | 6 × Number (2 decimals) | No | Rolling daily totals; blank (`null`) when `-9999.0` |
| `RainMidnightMm` | Number (2 decimals) | No | Midnight-to-now total (col 12); blank when `-9999.0` |
| `Rain1HrMm` | Number (2 decimals) | No | Latest 1-hour total (col 13, stray `</a>` stripped); blank when `-9999.0` |
| `RainfallSeverity` | Choice | Yes | `None`, `Light`, `Moderate`, `Heavy`, `VeryHeavy`, `Offline` |
| `IsOfflineSensor` | Yes/No | Yes | `Yes` when `-9999.0` sentinel or all metrics null |
| `IsLatestReading` | Number (0 decimals) | Yes | `1` = current reading for station; `0` = historical (`< 1,200` active rows nationally) |
| `IngestRunId` | Single line of text | No | Flow run GUID |
| `RawSnapshotPath` | Single line of text | No | Server-relative path in `Raw_Telemetry_Snapshots` |

---

### List 4: `WaterLevel_Readings_Log`
*Indexed Columns (13 of 20 max): `Title` (CompositeKey), `StationID`, `GraphStationKey`, `StateCode`, `District`, `MainBasin`, `PartitionDate`, `StatePartitionKey`, `PruneBucketKey`, `IsLatestReading`, `AlertStatus`, `IsOfflineSensor`, `ThresholdAnomalyFlag`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `CompositeKey` = `{StationID}\|{ReadingTimestampISO}` |
| `StationID` | Single line of text | Yes | Strictly text (`0200012`, `2626401`, `2430411`) |
| `GraphStationKey` | Single line of text | Yes | Normalized `stationid` param (`2626003`) |
| `StateCode` | Single line of text | Yes | `PLS`..`WLP` |
| `StationName` | Single line of text | No | Station name |
| `District` | Single line of text | Yes | `Daerah` |
| `MainBasin` | Single line of text | Yes | `Lembangan` |
| `SubBasin` | Single line of text | No | `Sub Lembangan` |
| `ReadingTimestampISO` | Single line of text | No | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `ReadingTimestampUTC` | Date and Time | No | Parsed UTC equivalent for Power BI Incremental Refresh |
| `PartitionDate` | Single line of text | Yes | `YYYY-MM-DD` (MYT) |
| `StatePartitionKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}` |
| `PruneBucketKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}_B{0..5}` (4-hour bucket for LVT-safe Flow 5 prune) |
| `WaterLevelM` | Number (2 decimals) | No | Blank (`null`) when `-9999` / `-9999.0` |
| `NormalM`, `AlertM`, `WarningM`, `DangerM` | 4 × Number (2 decimals) | No | Thresholds parsed from table |
| `AlertStatus` | Choice | Yes | Strictly top-down: `Danger`, `Warning`, `Alert`, `Normal`, `Offline` |
| `DistanceToDangerM` | Number (2 decimals) | No | `DangerM - WaterLevelM` (negative means exceeded Danger) |
| `SourceCssStatusId` | Single line of text | No | Raw `id` attribute from `<a>` tag (e.g. `wldanger`) for drift comparison |
| `ThresholdAnomalyFlag` | Yes/No | Yes | `Yes` if critical thresholds `<= 0` (`2430410`) or non-monotonic (`2626401`); `No` for valid tidal `normalM <= 0` (`2430411`) |
| `IsOfflineSensor` | Yes/No | Yes | `Yes` when `WaterLevelM` is null |
| `IsLatestReading` | Number (0 decimals) | Yes | `1` = active snapshot; `0` = historical |
| `IngestRunId` | Single line of text | No | Flow run GUID |
| `RawSnapshotPath` | Single line of text | No | Server-relative path in `Raw_Telemetry_Snapshots` |

---

### List 5: `Alert_Review_Queue`
*Indexed Columns (9 of 20 max): `Title` (AlertDedupKey), `AlertActiveKey`, `StationKey`, `StateCode`, `StationID`, `Severity`, `ReviewStatus`, `PartitionDate`, `NearbyBranchCode`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `{DatasetType}\|{StationID}\|{ReadingTimestampISO}\|{Severity}` |
| `AlertActiveKey` | Single line of text | Yes | `{DatasetType}\|{StationID}` — deduplicates open incidents (`ReviewStatus ne 'Mitigated-Closed'`) |
| `StationKey` | Single line of text | Yes | `{RF\|WL}_{StationID}` — clean foreign key to `Stations_Master` / Power BI `Dim_Station` |
| `DatasetType` | Choice | No | `WaterLevel` or `Rainfall` |
| `StateCode` | Single line of text | Yes | `PLS`..`WLP` |
| `StationID` | Single line of text | Yes | Text ID |
| `GraphStationKey` | Single line of text | No | Co-located correlation key |
| `StationName` | Single line of text | No | Station name |
| `MainBasin` | Single line of text | No | River basin |
| `NearbyBranchCode` | Single line of text | Yes | Linked bank facility from `Stations_Master` |
| `Severity` | Choice | Yes | `Danger`, `Warning`, `VeryHeavyRain`, `HeavyRain` (Flow 3 maps `VeryHeavy->VeryHeavyRain`, `Heavy->HeavyRain`) |
| `MeasuredValue` | Number (2 decimals) | No | Water level (m) or 1-hr rainfall (mm) |
| `DangerThresholdM` | Number (2 decimals) | No | Applicable Danger threshold (if WaterLevel) |
| `CoLocatedRain1HrMm` | Number (2 decimals) | No | Joined via `GraphStationKey` during Flow 3 |
| `PartitionDate` | Single line of text | Yes | `YYYY-MM-DD` |
| `ReviewStatus` | Choice | Yes | `PendingReview`, `Approved-Escalated`, `Verified-FalsePositive`, `Mitigated-Closed` |
| `LastNotifiedUtc` | Date and Time | No | Enforces 6-hour Teams/Outlook notification cooldown on persistent floods |
| `LastUpdatedISO` | Single line of text | No | Latest telemetry timestamp merged silently during cooldown |
| `AnalystRiskScore` | Number (0 decimals) | No | `1`–`5` composite score from Power Apps / Pre-Filled Forms |
| `AnalystComments` | Multiple lines of text | No | Duty officer notes & branch action taken |
| `ReviewedBy` | Person or Group | No | Entra ID user who verified |
| `ReviewedAtUtc` | Date and Time | No | Verification timestamp |
| `RawSnapshotPath` | Single line of text | No | Immutable evidence link |

---

### List 6: `Pipeline_Audit_Log`
*Indexed Columns (5 of 20 max): `Title` (IngestRunId), `StateCode`, `DatasetType`, `ExecutionStatus`, `PartitionDate`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes | `{IngestRunId}_{DatasetType}_{StateCode}` |
| `IngestRunId` | Single line of text | No | Flow 1 / `FL1C` / `FL2A` / `FL2B` run GUID |
| `DatasetType` | Choice | Yes | `Rainfall` or `WaterLevel` |
| `StateCode` | Single line of text | Yes | `PLS`..`WLP` |
| `PartitionDate` | Single line of text | Yes | `YYYY-MM-DD` |
| `IngestionOption` | Choice | No | `OptionA_PowerBI`, `OptionB_HTTP`, `OptionC_DropZone` |
| `HttpStatusCode` | Number (0 decimals) | No | HTTP status (`200`, `403`, `429`, etc.) |
| `ExecutionStatus` | Choice | Yes | `OK`, `WAF_BLOCKED`, `SCHEMA_DRIFT`, `RETRY_EXHAUSTED`, `SCRIPT_ERROR` |
| `RowsParsed` | Number (0 decimals) | No | Total parsed stations |
| `RowsInserted` | Number (0 decimals) | No | Net-new rows appended to Excel/SharePoint |
| `RowsDeduplicated` | Number (0 decimals) | No | Duplicate rows skipped |
| `OfflineSensorCount` | Number (0 decimals) | No | `-9999` / null stations |
| `AlertTriggerCount` | Number (0 decimals) | No | `Danger` + `Warning` or `Rain1Hr >= 30` |
| `RawSnapshotPath` | Single line of text | No | Archived HTML or quarantine path |
| `ErrorDetail` | Multiple lines of text | No | Truncated diagnostic snippet (max 2,000 chars) |

---

## 3. Excel Online Staging Table Schemas (`Excel_Staging_Workbooks`)

All text-identifier columns MUST receive `setNumberFormat("@")` **before** `table.addRows(-1, chunk)` in `03_OFFICE_SCRIPTS_BLUEPRINT.md` to protect leading-zero IDs such as `0200012`.

### Table 1: `tblRainfallReadings` (`FloodTelemetry_Rainfall_Staging.xlsx` -> `Rainfall_Staging`)
| Col Index (0-based) | Column Header | Excel NumberFormat | Source / Transformation |
| :--- | :--- | :--- | :--- |
| `0` | `CompositeKey` | `@` (Text) | `${stationId}\|${readingTimestampIso}` (resolved by `getColumnByName("CompositeKey")`) |
| `1` | `StateCode` | `@` (Text) | `PLS`..`WLP` |
| `2` | `StationID` | `@` (Text) | Preserved text ID (`0200012`, `2430002`, `2626003`) |
| `3` | `GraphStationKey` | `@` (Text) | Normalized `stationid` param (`2626003`) |
| `4` | `StationName` | General | Trimmed text |
| `5` | `District` | General | Trimmed text |
| `6` | `ReadingTimestampISO` | `@` (Text) | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `7` | `PartitionDate` | `@` (Text) | `YYYY-MM-DD` (resolved by `getColumnByName("PartitionDate")`) |
| `8` | `DailyDatesCsv` | `@` (Text) | 6 comma-separated ISO dates (`T-6..T-1`) |
| `9` | `RainT6Mm` | `0.00` | Number or `""` when `-9999.0` |
| `10` | `RainT5Mm` | `0.00` | Number or `""` when `-9999.0` |
| `11` | `RainT4Mm` | `0.00` | Number or `""` when `-9999.0` |
| `12` | `RainT3Mm` | `0.00` | Number or `""` when `-9999.0` |
| `13` | `RainT2Mm` | `0.00` | Number or `""` when `-9999.0` |
| `14` | `RainT1Mm` | `0.00` | Number or `""` when `-9999.0` |
| `15` | `RainMidnightMm` | `0.00` | Number or `""` when `-9999.0` |
| `16` | `Rain1HrMm` | `0.00` | Number or `""` when `-9999.0` |
| `17` | `RainfallSeverity` | General | `None`, `Light`, `Moderate`, `Heavy`, `VeryHeavy`, `Offline` |
| `18` | `IsOfflineSensor` | General | Boolean (`true`/`false`) |
| `19` | `IngestRunId` | `@` (Text) | Flow run ID |
| `20` | `RawSnapshotPath` | `@` (Text) | Path in `Raw_Telemetry_Snapshots` |
| `21` | `PruneBucketKey` | `@` (Text) | `${stateCode}_${partitionDate}_B${0..5}` |

### Table 2: `tblWaterLevelReadings` (`FloodTelemetry_WaterLevel_Staging.xlsx` -> `WaterLevel_Staging`)
| Col Index (0-based) | Column Header | Excel NumberFormat | Source / Transformation |
| :--- | :--- | :--- | :--- |
| `0` | `CompositeKey` | `@` (Text) | `${stationId}\|${readingTimestampIso}` (resolved by `getColumnByName("CompositeKey")`) |
| `1` | `StateCode` | `@` (Text) | `PLS`..`WLP` |
| `2` | `StationID` | `@` (Text) | Preserved text ID (`0200012`, `2626401`, `2430411`) |
| `3` | `GraphStationKey` | `@` (Text) | Normalized `stationid` param (`2626003`) |
| `4` | `StationName` | General | Trimmed text |
| `5` | `District` | General | Trimmed text |
| `6` | `MainBasin` | General | `Lembangan` |
| `7` | `SubBasin` | General | `Sub Lembangan` |
| `8` | `ReadingTimestampISO` | `@` (Text) | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `9` | `PartitionDate` | `@` (Text) | `YYYY-MM-DD` (resolved by `getColumnByName("PartitionDate")`) |
| `10` | `WaterLevelM` | `0.00` | Number or `""` when `-9999` / `-9999.0` |
| `11` | `NormalM` | `0.00` | Number or `""` |
| `12` | `AlertM` | `0.00` | Number or `""` |
| `13` | `WarningM` | `0.00` | Number or `""` |
| `14` | `DangerM` | `0.00` | Number or `""` |
| `15` | `AlertStatus` | General | `Danger`, `Warning`, `Alert`, `Normal`, `Offline` |
| `16` | `DistanceToDangerM` | `0.00` | `DangerM - WaterLevelM` or `""` |
| `17` | `SourceCssStatusId` | `@` (Text) | Raw `<a id='...'>` value (`wl`, `wldanger`, etc.) |
| `18` | `ThresholdAnomalyFlag` | General | Boolean (`true` on `2626401` / `2430410`, `false` on tidal `2430411`) |
| `19` | `IsOfflineSensor` | General | Boolean (`true`/`false`) |
| `20` | `IngestRunId` | `@` (Text) | Flow run ID |
| `21` | `RawSnapshotPath` | `@` (Text) | Path in `Raw_Telemetry_Snapshots` |
| `22` | `PruneBucketKey` | `@` (Text) | `${stateCode}_${partitionDate}_B${0..5}` |

---

## 4. SharePoint 5,000-Item List View Threshold (LVT) Governance

1. **Realistic National Volume Math (~1,800 Active Stations):**
   - Hourly baseline: `~1,000` Rainfall + `~800` Water Level = `~1,800` rows/hour = **`~43,200` rows/day** (`~302,400` rows across 7 active days).
   - High-density state (Sarawak `SRK`, `~300` stations): `~7,200` rows/day at 60-min polling, and **`~14,400` rows/day** during 30-min monsoon surge—exceeding 5,000 items even within a single `StatePartitionKey` day.
2. **Indexed Query Patterns (Every Query Returns `< 2,400` Items, All `Get items` Set `Top Count = 5000`):**
   - **Pre-Fetch Active State (`FL2A` / `FL2B`):** `StateCode eq 'SRK' and IsLatestReading eq 1` (`<= 350` items).
   - **Copilot Studio National Breaches:** `IsLatestReading eq 1 and (AlertStatus eq 'Danger' or AlertStatus eq 'Warning')` (`< 150` items nationally).
   - **Flow 5 Sliding 3-Day Prune (`D-9`, `D-8`, `D-7`):** Equality filter on 4-hour bucket `PruneBucketKey eq 'SRK_2026-12-03_B2' and IsLatestReading eq 0` (`~300 × 8 = <= 2,400` rows even at 30-min surge—never scans `> 5,000` items!).
   - **Open Alert Deduplication (`FL3`):** `AlertActiveKey eq 'WaterLevel|2626401' and ReviewStatus ne 'Mitigated-Closed'` (`0` or `1` item).
3. **Never Sort or Group Unindexed Views:** Default SharePoint UI views MUST filter `IsLatestReading eq 1` OR `PartitionDate eq '[Today]'` so human browsing never hits LVT errors.
