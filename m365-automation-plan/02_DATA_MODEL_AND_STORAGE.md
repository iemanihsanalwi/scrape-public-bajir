# Data Model, Station Identity Strategy & Storage Hierarchy

**SharePoint Site:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry`  
**Site Sensitivity Label:** `Internal-Operational-Banking`  
**LVT Guardrail:** Max `5,000` items per SharePoint query/view; max `20` user-created indexed columns per list; rolling `7`-day active log window.  
**Specification Status:** `PROPOSED` (grounded in `CONFIRMED` 2026-12-13 Johor POC schemas; live SharePoint provisioning and 16-state scale `REQUIRES VALIDATION`).

---

## 1. Deterministic Station Identity & Collision-Handling Strategy

### Why the Previous Identity Model Is `SUPERSEDED`
The 2026-12-13 Johor Rainfall POC (`220` rows) disproved two foundational assumptions:
1. **`StationID` is not unique across distinct physical stations:** Three separate station pairs in Johor share the same source `StationID`:
   - `1832001`: `Felda Air Hitam` (Kluang, `rf-graph/?stationid=1932001`) vs. `Empangan Machap` (Kluang, `rf-graph/?stationid=1832001`).
   - `2027001`: `Air Hitam Bt. 15` (Muar, `rf-graph/?stationid=25905`) vs. `Telok Rimba` (Tangkak, `rf-graph/?stationid=SG MUAR`).
   - `1835001`: `Layang-Layang` (Kluang, `rf-graph/?stationid=2230190`) vs. `Ladang Pekan` (Kota Tinggi, `rf-graph/?stationid=25925`).
2. **`StationID` can be missing or a placeholder:** Observed values include `"No Data"` (4 Johor Rainfall rows, 2 Johor Water Level rows) and empty `""` (Row 60 Water Level: `Sg. Kepala Orang di Kg. Sri Jaya`, `wl-graph/?stationid=27226`).
3. **Alphanumeric and leading-zero IDs exist in both datasets:** `0200012`, `0001234`, `0340761WL`, `0320091RF`.

Therefore, the previous keys (`StationID|ReadingTimestampISO` and `{RF|WL}_{StationID}`) are **`SUPERSEDED`** because they cause silent record overwriting, accidental merging of distinct physical stations, and key collisions on `"No Data"` rows.

### Stability Evaluation of Candidate Identity Components
| Candidate Field | Observed Stability & Behavior | Role in Revised Identity Model |
| :--- | :--- | :--- |
| **`DatasetType` (`RF` \| `WL`)** | Deterministic per endpoint (`CONFIRMED`). | Required prefix (`RF` or `WL`). |
| **`StateCode` (`PLS`..`WLP`)** | Deterministic per query branch / `Stations_Master` lookup (`CONFIRMED`). | Required namespace scope so generic graph aliases (e.g., `25893` or `SG_MUAR`) cannot collide across states. |
| **`SourceGraphId` (`href` `stationid=`)** | Present on all `220` JHR Rainfall and `97` JHR Water Level rows (`CONFIRMED`). Separates all `3` duplicate `StationID` pairs and all `"No Data"`/empty rows. Normalized (`GraphStationKey`): URL-decode, trim, strip trailing `_`, replace whitespace runs with `_`, uppercase (preserving `"SG MUAR"` -> `SG_MUAR`). **Risk:** Not formally guaranteed immutable by JPS (`REQUIRES VALIDATION` across 15 states and time). | Primary physical-station disambiguator (`G:{GraphStationKey}`) when present and unique within `(DatasetType, StateCode)`. |
| **`SourceStationID` (`ID Stesen`)** | Preserved **verbatim as text** (`0200012`, `0340761WL`, `"No Data"`, `""`). Never converted to numeric. Useful secondary identifier when unique and non-placeholder, or when no graph `href` exists. | Fallback primary key (`S:{SourceStationID}`) ONLY when `GraphStationKey` is absent AND `SourceStationID` is valid and unique in the payload. |
| **`StationName` & `District`** | Subject to spelling/abbreviation changes (e.g., `Kg.` vs `Kampung`, `(F2)`, punctuation edits). | **Never** embedded in primary keys; retained as descriptive attributes and used in operational audit review if a station's graph key ever changes. |

### Revised Deterministic Key Formulas (`PROPOSED`)
Let `DatasetPrefix` = `RF` or `WL`, `StateCode` = uppercase 3-letter code, and `PlaceholderCheck(StationID)` = true when trimmed `StationID` is `""` or case-insensitively matches `no data`, `-`, `n/a`, or `null`.

1. **Two-Pass Batch Resolution inside Office Scripts:**
   - **Pass 1:** Extract all raw rows, count occurrences of each valid (non-placeholder) `SourceStationID` within the payload, and compute candidate `CanonicalStationKey`:
     - If `GraphStationKey !== ""` -> `{DatasetPrefix}|{StateCode}|G:{GraphStationKey}`
     - Else if `!PlaceholderCheck(StationID)` AND `SourceStationID` count `=== 1` -> `{DatasetPrefix}|{StateCode}|S:{StationID.toUpperCase()}`
     - Else -> `""` (cannot resolve).
   - **Pass 2 (Hard-Collision Guard):** Count occurrences of every non-empty candidate `CanonicalStationKey` within the payload. If any candidate key appears **`> 1` time** in the same `(DatasetType, StateCode)` payload (meaning even the graph key failed to disambiguate), **do NOT invent a synthetic suffix or silently merge**. Mark all colliding rows as `Unresolved_Quarantined` and emit them to `quarantinedRows` with an explicit audit reason.
2. **Resulting Identifiers:**
   - **`CanonicalStationKey` (`StationKey`):** Unique physical station identifier (e.g., `RF|JHR|G:1932001` for `1832001` Felda Air Hitam vs `RF|JHR|G:1832001` for `1832001` Empangan Machap; `RF|JHR|G:SG_MUAR` for `2027001` Telok Rimba; `WL|JHR|G:27226` for empty-ID `Sg. Kepala Orang di Kg. Sri Jaya`).
   - **`CoLocatedSiteKey`:** `GraphStationKey !== "" ? "{StateCode}|{GraphStationKey}" : ""` (e.g., `JHR|2626003`, `JHR|SG_MUAR`).
   - **`CompositeKey` (Measurement PK):** `{CanonicalStationKey}|{ReadingTimestampISO}`.
   - **`AlertActiveKey`:** `{CanonicalStationKey}` (scoped per physical station, never raw `StationID`).
   - **`AlertDedupKey` (`Alert_Review_Queue.Title`):** `{CanonicalStationKey}|{ReadingTimestampISO}|{Severity}`.

### `IdentityResolutionStatus` & Operational Alerting Rules
| `IdentityResolutionStatus` | Condition | Storage & Alert Behavior |
| :--- | :--- | :--- |
| `Resolved` | Valid unique `SourceStationID` AND unique `GraphStationKey`. | Stored in `Stations_Master` & Logs; eligible for automated `FL3` alerts. |
| `CollisionDisambiguatedByGraph` | Duplicate valid `SourceStationID` in payload (e.g., `1832001`, `2027001`, `1835001`), cleanly disambiguated by unique `GraphStationKey`. | Stored as separate `Stations_Master` & Log rows; eligible for automated `FL3` alerts with collision-disambiguated badge. |
| `MissingSourceId_GraphFallback` | Missing/empty/`"No Data"` `SourceStationID`, uniquely keyed by `GraphStationKey` (e.g., `26047`, `26050`, `26051`, `26007`, `27226`). | Stored in `Stations_Master` & Logs with explicit flag; **excluded from automated branch-impact alerting (`FL3`)** until BCM verifies and maps `NearbyBranchCode`. |
| `SourceIdOnly_NoGraphKey` | Valid unique `SourceStationID`, no graph `href` in HTML. | Stored in `Stations_Master` & Logs; eligible for automated `FL3` alerts. |
| `Unresolved_Quarantined` | Both `SourceStationID` and `GraphStationKey` are missing/invalid, OR duplicate `SourceStationID` has no graph key, OR `> 1` rows collide on the same candidate `CanonicalStationKey`. | **Excluded** from `Stations_Master`, active Logs, and `FL3` alerts. Written to `quarantinedRows` in script output and audited in `Pipeline_Audit_Log` + raw HTML snapshot. |

### Migration / Existing-Row Note
If any rows were already ingested under the superseded `{RF|WL}_{StationID}` or `{StationID}|{Timestamp}` keys during early prototyping, clear or migrate staging workbooks and SharePoint log lists before Wave 1 cutover rather than mixing key formats.

---

## 2. SharePoint Document Libraries

### Library A: `Raw_Telemetry_Snapshots` (Purview Immutable)
- **Versioning:** Major versions only (immutable append-only naming guarantees 1 file per capture).
- **Purview Retention:** `BCM-Telemetry-Immutable-1Yr` (365-day immutable retention lock).
- **Permission:** `SG-FloodTel-ServiceAccounts` assigned custom `Contribute-NoDelete`.
- **Indexed Columns:** `DatasetType` (Choice), `StateCode` (Text), `CaptureDate` (Date), `IngestRunId` (Text), `ParseStatus` (Choice).

```text
Raw_Telemetry_Snapshots/
├── Rainfall/
│   └── {STATE_CODE}/                    # e.g., JHR, PHG, SEL (all 16 states)
│       └── {YYYY-MM-DD}/                # e.g., 2026-12-13
│           └── Rainfall_{STATE_CODE}_{YYYYMMDD}T{HHmmss}Z_{IngestRunId}.html
├── WaterLevel/
│   └── {STATE_CODE}/
│       └── {YYYY-MM-DD}/
│           └── WaterLevel_{STATE_CODE}_{YYYYMMDD}T{HHmmss}Z_{IngestRunId}.html
├── Quarantine/                          # Immutable Akamai WAF / unexpected HTML / schema drift evidence (Flow 4)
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
- **48-Hour Retention & Payload Budget:** Excel is strictly a 48-hour parse and deduplication buffer (not an archive). At 48 hours (`~48k` rows max per workbook), reading only Column 0 (`CompositeKey`, ~44 bytes/key) yields **`~2.1 MB`** (safely below the **5 MB** Office Scripts limit and **25 MB** Excel Online workbook limit). Flow 5 invokes `pruneStagingOlderThan48Hours.ts` every 12 hours (`02:15` & `14:15` MYT) keyed on monotonic `IngestDate` (`YYYY-MM-DD` MYT) so stale station readings (`ReadingTimestampISO`) never block pruning.

### Library C: `DropZone_Inbound` (Non-Immutable Option C Drop-Zone)
- **Purpose:** Dedicated flat root document library for Option C fallback and manual uploads. Synced via OneDrive shortcut on BCM duty workstations.
- **Purview Retention:** **None** (no retention lock) so `FL1C_DropZone_AutoIngest` can delete transient uploads immediately after archiving byte-exact HTML into immutable `Raw_Telemetry_Snapshots`.

---

## 3. SharePoint Lists Schema (`<= 20` Indexed Columns Enforced Per List)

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
*Purpose: Authoritative physical-station directory keyed on `CanonicalStationKey`, linking co-located Rainfall and Water Level sensors via `CoLocatedSiteKey`, resolving `FL1C` uploads, and mapping corporate bank branches.*  
*Indexed Columns (10 of 20 max): `Title` (CanonicalStationKey), `StationID`, `GraphStationKey`, `CoLocatedSiteKey`, `StateCode`, `DatasetType`, `District`, `IdentityResolutionStatus`, `NearbyBranchCode`, `BranchCriticality`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `CanonicalStationKey` (`{RF\|WL}\|{StateCode}\|G:{GraphStationKey}` or `S:{SourceStationID}`) |
| `StationID` | Single line of text | Yes | Verbatim source `ID Stesen` (`0200012`, `0340761WL`, `1832001`, `"No Data"`, or `""`) |
| `DatasetType` | Choice | Yes | `Rainfall` or `WaterLevel` |
| `GraphStationKey` | Single line of text | Yes | Normalized graph key (spaces -> `_`, uppercase, trailing `_` stripped, e.g., `2626003`, `SG_MUAR`, or `""`) |
| `GraphStationKeyRaw` | Single line of text | No | Exact URL-decoded `stationid` param from `href` (e.g., `2626003_`, `SG MUAR`, or `""`) for audit traceability |
| `CoLocatedSiteKey` | Single line of text | Yes | `{StateCode}\|{GraphStationKey}` when `GraphStationKey` non-empty (prevents cross-state graph collision) |
| `IdentityResolutionStatus` | Choice | Yes | `Resolved`, `CollisionDisambiguatedByGraph`, `MissingSourceId_GraphFallback`, `SourceIdOnly_NoGraphKey` |
| `StateCode` | Single line of text | Yes | Foreign key to `State_Config.Title` |
| `StationName` | Single line of text | No | Normalized station name |
| `District` | Single line of text | Yes | `Daerah` |
| `MainBasin` | Single line of text | No | `Lembangan` (Water Level; `N/A` for Rainfall) |
| `SubBasin` | Single line of text | No | `Sub Lembangan` (Water Level) |
| `NormalLevelM` | Number (2 decimals) | No | Reference threshold (may be `<= 0` or blank `null` when `-`) |
| `AlertLevelM` | Number (2 decimals) | No | `Waspada` threshold (`0.00` valid on stations such as `1436401`) |
| `WarningLevelM` | Number (2 decimals) | No | `Amaran` threshold |
| `DangerLevelM` | Number (2 decimals) | No | `Bahaya` threshold |
| `ThresholdAnomalyFlag` | Yes/No | No | `Yes` when thresholds missing, all-zero unconfigured, `NormalOutOfOrder`, or `CriticalNonMonotonic` |
| `ThresholdAnomalyType` | Choice | No | `None`, `MissingThresholds`, `AllZeroUnconfigured`, `NormalOutOfOrder`, `CriticalNonMonotonic` |
| `NearbyBranchCode` | Single line of text | Yes | Corporate bank branch / vault / DC code (pre-mapped by BCM team) |
| `NearbyBranchName` | Single line of text | No | Human-readable facility name |
| `BranchCriticality` | Choice | Yes | `Tier1-HQ/DC`, `Tier2-CashHub`, `Tier3-RetailBranch`, `None` |
| `LastReadingTimestampISO` | Single line of text | No | Latest ISO 8601 `+08:00` reading observed |
| `IsActiveSensor` | Yes/No | No | `No` if current reading metrics are offline |

---

### List 3: `Rainfall_Readings_Log`
*Indexed Columns (16 of 20 max): `Title` (CompositeKey), `StationKey`, `StationID`, `GraphStationKey`, `StateCode`, `District`, `ReadingTimestampUTC`, `PartitionDate`, `StatePartitionKey`, `PruneBucketKey`, `IsLatestReading`, `RainfallSeverity`, `IsOfflineSensor`, `IdentityResolutionStatus`, `DataQualityStatus`, `IsStaleReading`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `CompositeKey` = `{CanonicalStationKey}\|{ReadingTimestampISO}` |
| `StationKey` | Single line of text | Yes | `CanonicalStationKey` (`Stations_Master.Title`) |
| `StationID` | Single line of text | Yes | Verbatim text `ID Stesen` (`0200012`, `0320091RF`, `1832001`, `"No Data"`, etc.) |
| `GraphStationKey` | Single line of text | Yes | Normalized graph key (`2626003`, `SG_MUAR`, or `""`) |
| `SourceGraphIdRaw` | Single line of text | No | Verbatim `stationid` param from `href` |
| `IdentityResolutionStatus` | Choice | Yes | `Resolved`, `CollisionDisambiguatedByGraph`, `MissingSourceId_GraphFallback`, `SourceIdOnly_NoGraphKey` |
| `StateCode` | Single line of text | Yes | `PLS`..`WLP` |
| `StationName` | Single line of text | No | Station name |
| `District` | Single line of text | Yes | `Daerah` |
| `ReadingTimestampISO` | Single line of text | No | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `ReadingTimestampUTC` | Date and Time | Yes | Indexed UTC timestamp for LVT-safe Power BI Incremental Refresh |
| `PartitionDate` | Single line of text | Yes | `YYYY-MM-DD` (MYT, from station reading timestamp) |
| `StatePartitionKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}` e.g. `JHR_2026-12-13` |
| `PruneBucketKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}_B{0..5}` (4-hour bucket for `<= 2,400` LVT-safe Flow 5 prune) |
| `DailyDatesCsv` | Single line of text | No | 6 dynamic ISO dates (`T-6..T-1`) extracted from table headers |
| `RainT6Mm` .. `RainT1Mm` | 6 × Number (2 decimals) | No | Rolling daily totals; blank (`null`) when `-9999.0` |
| `RainMidnightMm` | Number (2 decimals) | No | Midnight-to-now total (col 12); blank when `-9999.0` |
| `Rain1HrMm` | Number (2 decimals) | No | Latest 1-hour total (col 13, stray `</a>` stripped); blank when `-9999.0`; never inferred from Midnight |
| `RainfallSeverity` | Choice | Yes | `None`, `Light`, `Moderate`, `Heavy`, `VeryHeavy`, `Unavailable`, `Offline` |
| `DataQualityStatus` | Choice | Yes | `Complete`, `PartialHistoricalMissing`, `CurrentMetricMissing`, `Offline` |
| `HasPartialSensorFailure` | Yes/No | No | `Yes` when `-9999.0`/missing historical or partial current fields occur alongside valid data (e.g., `2430002`) |
| `HistoricalValidDaysCount` | Number (0 decimals) | No | `0`..`6` count of non-null historical daily fields |
| `IsOfflineSensor` | Yes/No | Yes | `Yes` ONLY when both `Rain1HrMm` and `RainMidnightMm` are null |
| `IsStaleReading` | Yes/No | Yes | `Yes` when `ReadingAgeMinutes > 120` relative to capture UTC |
| `ReadingAgeMinutes` | Number (0 decimals) | No | Capture time minus reading time in minutes |
| `IsLatestReading` | Number (0 decimals) | Yes | `1` = current reading for `StationKey`; `0` = historical |
| `IngestRunId` | Single line of text | No | Flow run GUID |
| `RawSnapshotPath` | Single line of text | No | Server-relative path in `Raw_Telemetry_Snapshots` |

---

### List 4: `WaterLevel_Readings_Log`
*Indexed Columns (17 of 20 max): `Title` (CompositeKey), `StationKey`, `StationID`, `GraphStationKey`, `StateCode`, `District`, `MainBasin`, `ReadingTimestampUTC`, `PartitionDate`, `StatePartitionKey`, `PruneBucketKey`, `IsLatestReading`, `AlertStatus`, `IsOfflineSensor`, `ThresholdAnomalyFlag`, `IdentityResolutionStatus`, `IsStaleReading`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `CompositeKey` = `{CanonicalStationKey}\|{ReadingTimestampISO}` |
| `StationKey` | Single line of text | Yes | `CanonicalStationKey` (`Stations_Master.Title`) |
| `StationID` | Single line of text | Yes | Verbatim text `ID Stesen` (`0200012`, `0340761WL`, `2626401`, `"No Data"`, `""`) |
| `GraphStationKey` | Single line of text | Yes | Normalized graph key (`2626003`, `SG_MUAR`, or `""`) |
| `SourceGraphIdRaw` | Single line of text | No | Verbatim `stationid` param from `href` |
| `IdentityResolutionStatus` | Choice | Yes | `Resolved`, `CollisionDisambiguatedByGraph`, `MissingSourceId_GraphFallback`, `SourceIdOnly_NoGraphKey` |
| `StateCode` | Single line of text | Yes | `PLS`..`WLP` |
| `StationName` | Single line of text | No | Station name |
| `District` | Single line of text | Yes | `Daerah` |
| `MainBasin` | Single line of text | Yes | `Lembangan` |
| `SubBasin` | Single line of text | No | `Sub Lembangan` |
| `ReadingTimestampISO` | Single line of text | No | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `ReadingTimestampUTC` | Date and Time | Yes | Indexed UTC timestamp for LVT-safe Power BI Incremental Refresh |
| `PartitionDate` | Single line of text | Yes | `YYYY-MM-DD` (MYT) |
| `StatePartitionKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}` |
| `PruneBucketKey` | Single line of text | Yes | `{StateCode}_{PartitionDate}_B{0..5}` |
| `WaterLevelM` | Number (2 decimals) | No | Negative MSL values preserved (`-1.27`, `-0.72`, etc.); blank (`null`) when `<= -999` or `-` |
| `NormalM`, `AlertM`, `WarningM`, `DangerM` | 4 × Number (2 decimals) | No | Parsed thresholds; `0.00` preserved; `-` stored as blank `null` |
| `AlertStatus` | Choice | Yes | `Danger`, `Warning`, `Alert`, `Normal`, `ThresholdUncertain`, `NoThreshold`, `Offline` |
| `DistanceToDangerM` | Number (2 decimals) | No | `DangerM - WaterLevelM` ONLY when `ThresholdValidationStatus` is `Valid` or `ValidWithNormalAnomaly`; else `null` |
| `SourceCssStatusId` | Single line of text | No | Extracted from `<td data-th='wl' id='...'>` first, falling back to `<a id='...'>` |
| `ThresholdAnomalyFlag` | Yes/No | Yes | `Yes` for missing/all-zero/`NormalOutOfOrder`/`CriticalNonMonotonic`; `No` when strictly monotonic (even with `0.00` Alert/Normal such as `1436401`) |
| `ThresholdAnomalyType` | Choice | No | `None`, `MissingThresholds`, `AllZeroUnconfigured`, `NormalOutOfOrder`, `CriticalNonMonotonic` |
| `ThresholdValidationStatus` | Choice | No | `Valid`, `ValidWithNormalAnomaly`, `UncertainCriticalOrder`, `Unavailable` |
| `IsOfflineSensor` | Yes/No | Yes | `Yes` when `WaterLevelM` is null |
| `IsStaleReading` | Yes/No | Yes | `Yes` when `ReadingAgeMinutes > 120` |
| `ReadingAgeMinutes` | Number (0 decimals) | No | Capture time minus reading time in minutes |
| `IsLatestReading` | Number (0 decimals) | Yes | `1` = active snapshot; `0` = historical |
| `IngestRunId` | Single line of text | No | Flow run GUID |
| `RawSnapshotPath` | Single line of text | No | Server-relative path in `Raw_Telemetry_Snapshots` |

---

### List 5: `Alert_Review_Queue`
*Indexed Columns (9 of 20 max): `Title` (AlertDedupKey), `AlertActiveKey`, `StationKey`, `StateCode`, `StationID`, `Severity`, `ReviewStatus`, `PartitionDate`, `NearbyBranchCode`*

| Column Name | SharePoint Type | Indexed | Notes |
| :--- | :--- | :--- | :--- |
| `Title` | Single line of text | Yes (Unique) | `{CanonicalStationKey}\|{ReadingTimestampISO}\|{Severity}` |
| `AlertActiveKey` | Single line of text | Yes | `{CanonicalStationKey}` — deduplicates open incidents (`ReviewStatus ne 'Mitigated-Closed'`) without merging colliding `StationID`s |
| `StationKey` | Single line of text | Yes | `CanonicalStationKey` — unambiguous FK to `Stations_Master` / Power BI `Dim_Station` |
| `DatasetType` | Choice | No | `WaterLevel` or `Rainfall` |
| `StateCode` | Single line of text | Yes | `PLS`..`WLP` |
| `StationID` | Single line of text | Yes | Verbatim text `ID Stesen` |
| `GraphStationKey` | Single line of text | No | Normalized graph key |
| `IdentityResolutionStatus` | Choice | No | `Resolved`, `CollisionDisambiguatedByGraph`, `SourceIdOnly_NoGraphKey` (`MissingSourceId_GraphFallback` and `Unresolved_Quarantined` are blocked from auto-alerting) |
| `StationName` | Single line of text | No | Station name |
| `MainBasin` | Single line of text | No | River basin |
| `NearbyBranchCode` | Single line of text | Yes | Linked bank facility from `Stations_Master` |
| `Severity` | Choice | Yes | `Danger`, `Warning`, `VeryHeavyRain`, `HeavyRain` |
| `MeasuredValue` | Number (2 decimals) | No | Water level (m) or 1-hr rainfall (mm) |
| `DangerThresholdM` | Number (2 decimals) | No | Applicable Danger threshold (if WaterLevel) |
| `ThresholdAnomalyType` | Choice | No | `None`, `NormalOutOfOrder`, etc. |
| `CoLocatedRain1HrMm` | Number (2 decimals) | No | Joined via `CoLocatedSiteKey` (`StateCode` + `GraphStationKey`) during Flow 3 |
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
| `HttpStatusCode` | Number (0 decimals) | No | HTTP status (`200`, `403`, `429`, `503`, etc.) |
| `ExecutionStatus` | Choice | Yes | `OK`, `OK_WITH_WARNINGS`, `WAF_BLOCKED`, `RATE_LIMITED`, `UNEXPECTED_HTML`, `SCHEMA_DRIFT`, `UPSTREAM_SERVER_ERROR`, `TIMEOUT`, `RETRY_EXHAUSTED`, `SCRIPT_ERROR` |
| `RowsExtracted` | Number (0 decimals) | No | Total candidate rows extracted from `normaltable1` |
| `RowsParsed` | Number (0 decimals) | No | Valid + disambiguated rows (`RowsInserted + RowsDeduplicated`) |
| `RowsInserted` | Number (0 decimals) | No | Net-new rows appended to Excel/SharePoint |
| `RowsDeduplicated` | Number (0 decimals) | No | Duplicate rows skipped |
| `RowsQuarantined` | Number (0 decimals) | No | Unresolvable/hard-colliding identity rows withheld from logs/alerts |
| `RowsRejectedMalformed` | Number (0 decimals) | No | Structurally invalid/corrupt HTML rows rejected with reason |
| `OfflineSensorCount` | Number (0 decimals) | No | Truly offline sensors |
| `PartialSensorFailureCount` | Number (0 decimals) | No | Rainfall rows with partial `-9999.0` / missing history alongside valid readings |
| `ThresholdAnomalyCount` | Number (0 decimals) | No | Water-level rows with threshold anomalies |
| `StaleReadingCount` | Number (0 decimals) | No | Rows with `ReadingAgeMinutes > 120` |
| `IdentityCollisionCount` | Number (0 decimals) | No | Rows with duplicate `SourceStationID` disambiguated by `GraphStationKey` |
| `MissingSourceIdCount` | Number (0 decimals) | No | Rows with empty/`"No Data"` `SourceStationID` resolved via `GraphStationKey` |
| `AlertTriggerCount` | Number (0 decimals) | No | Eligible `Danger`/`Warning` or `Rain1Hr >= 30` alerts forwarded to `FL3` |
| `RawSnapshotPath` | Single line of text | No | Archived HTML or quarantine path |
| `RejectionSummary` | Multiple lines of text | No | Compact JSON/text audit summary of quarantined/rejected rows & reasons (max 2,000 chars) |
| `ErrorDetail` | Multiple lines of text | No | Truncated diagnostic snippet (max 2,000 chars) |

---

## 4. Excel Online Staging Table Schemas (`Excel_Staging_Workbooks`)

All text-identifier columns MUST receive `setNumberFormat("@")` **before** `table.addRows(-1, chunk)` in `03_OFFICE_SCRIPTS_BLUEPRINT.md`.

### Table 1: `tblRainfallReadings` (`FloodTelemetry_Rainfall_Staging.xlsx` -> `Rainfall_Staging`, 28 Columns `0..27`)
| Col Index (0-based) | Column Header | Excel NumberFormat | Source / Transformation |
| :--- | :--- | :--- | :--- |
| `0` | `CompositeKey` | `@` (Text) | `${stationKey}\|${readingTimestampIso}` (`getColumnByName("CompositeKey")`) |
| `1` | `StationKey` | `@` (Text) | `CanonicalStationKey` (`RF\|${stateCode}\|G:...` or `S:...`) |
| `2` | `StateCode` | `@` (Text) | `PLS`..`WLP` |
| `3` | `StationID` | `@` (Text) | Verbatim text `ID Stesen` |
| `4` | `GraphStationKey` | `@` (Text) | Normalized graph key (or `""`) |
| `5` | `IdentityResolutionStatus` | `@` (Text) | Resolution classification enum |
| `6` | `StationName` | General | Trimmed text |
| `7` | `District` | General | Trimmed text |
| `8` | `ReadingTimestampISO` | `@` (Text) | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `9` | `PartitionDate` | `@` (Text) | `YYYY-MM-DD` (station reading date MYT) |
| `10` | `IngestDate` | `@` (Text) | `YYYY-MM-DD` (capture date MYT — `getColumnByName("IngestDate")` for monotonic pruning) |
| `11` | `DailyDatesCsv` | `@` (Text) | 6 comma-separated ISO dates (`T-6..T-1`) |
| `12` | `RainT6Mm` | `0.00` | Number or `""` when `-9999.0` |
| `13` | `RainT5Mm` | `0.00` | Number or `""` when `-9999.0` |
| `14` | `RainT4Mm` | `0.00` | Number or `""` when `-9999.0` |
| `15` | `RainT3Mm` | `0.00` | Number or `""` when `-9999.0` |
| `16` | `RainT2Mm` | `0.00` | Number or `""` when `-9999.0` |
| `17` | `RainT1Mm` | `0.00` | Number or `""` when `-9999.0` |
| `18` | `RainMidnightMm` | `0.00` | Number or `""` when `-9999.0` |
| `19` | `Rain1HrMm` | `0.00` | Number or `""` when `-9999.0` |
| `20` | `RainfallSeverity` | General | `None`, `Light`, `Moderate`, `Heavy`, `VeryHeavy`, `Unavailable`, `Offline` |
| `21` | `DataQualityStatus` | General | `Complete`, `PartialHistoricalMissing`, `CurrentMetricMissing`, `Offline` |
| `22` | `HasPartialSensorFailure` | General | Boolean (`true`/`false`) |
| `23` | `IsOfflineSensor` | General | Boolean (`true`/`false`) |
| `24` | `IsStaleReading` | General | Boolean (`true`/`false`) |
| `25` | `IngestRunId` | `@` (Text) | Flow run ID |
| `26` | `RawSnapshotPath` | `@` (Text) | Path in `Raw_Telemetry_Snapshots` |
| `27` | `PruneBucketKey` | `@` (Text) | `${stateCode}_${partitionDate}_B${0..5}` |

### Table 2: `tblWaterLevelReadings` (`FloodTelemetry_WaterLevel_Staging.xlsx` -> `WaterLevel_Staging`, 29 Columns `0..28`)
| Col Index (0-based) | Column Header | Excel NumberFormat | Source / Transformation |
| :--- | :--- | :--- | :--- |
| `0` | `CompositeKey` | `@` (Text) | `${stationKey}\|${readingTimestampIso}` (`getColumnByName("CompositeKey")`) |
| `1` | `StationKey` | `@` (Text) | `CanonicalStationKey` (`WL\|${stateCode}\|G:...` or `S:...`) |
| `2` | `StateCode` | `@` (Text) | `PLS`..`WLP` |
| `3` | `StationID` | `@` (Text) | Verbatim text `ID Stesen` |
| `4` | `GraphStationKey` | `@` (Text) | Normalized graph key (or `""`) |
| `5` | `IdentityResolutionStatus` | `@` (Text) | Resolution classification enum |
| `6` | `StationName` | General | Trimmed text |
| `7` | `District` | General | Trimmed text |
| `8` | `MainBasin` | General | `Lembangan` |
| `9` | `SubBasin` | General | `Sub Lembangan` |
| `10` | `ReadingTimestampISO` | `@` (Text) | `YYYY-MM-DDTHH:mm:ss+08:00` |
| `11` | `PartitionDate` | `@` (Text) | `YYYY-MM-DD` (station reading date MYT) |
| `12` | `IngestDate` | `@` (Text) | `YYYY-MM-DD` (capture date MYT — `getColumnByName("IngestDate")` for monotonic pruning) |
| `13` | `WaterLevelM` | `0.00` | Number or `""` when `<= -999` or `-` (negatives preserved) |
| `14` | `NormalM` | `0.00` | Number or `""` |
| `15` | `AlertM` | `0.00` | Number or `""` |
| `16` | `WarningM` | `0.00` | Number or `""` |
| `17` | `DangerM` | `0.00` | Number or `""` |
| `18` | `AlertStatus` | General | `Danger`, `Warning`, `Alert`, `Normal`, `ThresholdUncertain`, `NoThreshold`, `Offline` |
| `19` | `DistanceToDangerM` | `0.00` | `DangerM - WaterLevelM` or `""` |
| `20` | `SourceCssStatusId` | `@` (Text) | Raw `id` attribute (`td` then `a`) |
| `21` | `ThresholdAnomalyFlag` | General | Boolean (`true`/`false`) |
| `22` | `ThresholdAnomalyType` | `@` (Text) | `None`, `MissingThresholds`, `AllZeroUnconfigured`, `NormalOutOfOrder`, `CriticalNonMonotonic` |
| `23` | `ThresholdValidationStatus` | `@` (Text) | `Valid`, `ValidWithNormalAnomaly`, `UncertainCriticalOrder`, `Unavailable` |
| `24` | `IsOfflineSensor` | General | Boolean (`true`/`false`) |
| `25` | `IsStaleReading` | General | Boolean (`true`/`false`) |
| `26` | `IngestRunId` | `@` (Text) | Flow run ID |
| `27` | `RawSnapshotPath` | `@` (Text) | Path in `Raw_Telemetry_Snapshots` |
| `28` | `PruneBucketKey` | `@` (Text) | `${stateCode}_${partitionDate}_B${0..5}` |

---

## 5. SharePoint 5,000-Item List View Threshold (LVT) Governance

1. **National Volume Baseline (`~1,800`–`~2,500` Stations):**
   - Hourly baseline: `~1,800`–`~2,500` rows/hour = `~43,200`–`~60,000` rows/day (`~302k`–`~420k` rows across 7 active days).
   - High-density state (`SRK`, `~300` stations): `~7,200` rows/day (hourly), `~14,400` rows/day (30-min surge).
2. **Indexed Query Patterns (Every Query `< 2,400` Items, All `Get items` Set `Top Count = 5000`):**
   - **Pre-Fetch Active State (`FL2A` / `FL2B`):** `StateCode eq 'JHR' and IsLatestReading eq 1` (`<= 350` items; deactivated by **`StationKey`**, never `StationID`).
   - **Copilot Studio National Breaches:** `IsLatestReading eq 1 and (AlertStatus eq 'Danger' or AlertStatus eq 'Warning')` (`< 150` items nationally).
   - **Power BI Incremental Refresh (`OData.Feed`):** `$filter=ReadingTimestampUTC ge datetime'...' and ReadingTimestampUTC lt datetime'...'` against **indexed** `ReadingTimestampUTC` (`<= 2,500` rows/hour).
   - **Flow 5 Sliding 3-Day Prune (`D-9`, `D-8`, `D-7`):** `PruneBucketKey eq 'SRK_2026-12-03_B2' and IsLatestReading eq 0` (`<= 2,400` rows/query).
   - **Open Alert Deduplication (`FL3`):** `AlertActiveKey eq 'WL|JHR|G:2626003' and ReviewStatus ne 'Mitigated-Closed'` (`0` or `1` item).
3. **Never Sort or Group Unindexed Views:** Default SharePoint UI views MUST filter `IsLatestReading eq 1` OR `PartitionDate eq '[Today]'`.
