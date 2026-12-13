# Power Automate Cloud Flows Engineering Design

**Solution Name:** `BCM_FloodTelemetry_Phase1` (Managed Solution in `Prod-BCM-FloodTelemetry`)  
**Connection References:** `CR_SharePoint_RF_Tel` (`svc-floodtel-rf`), `CR_SharePoint_WL_Tel` (`svc-floodtel-wl`), `CR_Excel_RF_Tel` (`svc-floodtel-rf`), `CR_Excel_WL_Tel` (`svc-floodtel-wl`), `CR_Teams_Tel`, `CR_Outlook_Tel`, `CR_HTTP_Tel` (Option B Primary — `PENDING APPROVAL`), `CR_PowerBI_Tel` (Option A Conditional Alternative)  
**Specification Status:** `PROPOSED` (Johor single-shot `HTTP` GET connectivity `CONFIRMED` 2026-12-13; end-to-end M365 flow execution, 16-state scale, and DLP/InfoSec sign-off `REQUIRES VALIDATION` / `PENDING APPROVAL`).

> **Mandatory Child Flow Governance:**
> 1. In every Solution Child Flow (`FL2A`, `FL2B`, `FL3`, `FL4`), edit **Run only users** and bind every connector from `Provided by run-only user` to its fixed Connection Reference (`CR_*_Tel`).
> 2. Set **`Retry Policy = None`** on every `Run a Child Flow` action so 120s synchronous timeouts never trigger duplicate parallel runs.
> 3. Set **`Top Count = 5000`** on every SharePoint `Get items` action in `FL1`, `FL1C`, `FL2A`, `FL2B`, `FL3`, `FL5`, and Copilot Agent Flows so results never truncate at SharePoint's default `100`-item cap.

---

## 1. Throttling, Throughput & Concurrency Budget (~1,800–2,500 Stations)

| Limit Dimension | M365 Hard Limit | Architecture Math (16 States) | Flow Control |
| :--- | :--- | :--- | :--- |
| Office Scripts `Run script` daily | `1,600 / user / day` (resets 00:00 UTC) (`CONFIRMED`) | Hourly: `384 / acct / day`. 30m Surge: `768 / acct / day` across 2 dedicated accounts (`svc-floodtel-rf` + `svc-floodtel-wl`) = `48%` cap | Separate `FL2A` & `FL2B` using `CR_Excel_RF_Tel` & `CR_Excel_WL_Tel` |
| Office Scripts burst rate | `3 calls / 10 seconds` (`RunScriptProd`) (`CONFIRMED`) | `1 call / ~10s` per account | Mandatory `Delay 4 seconds` inside `FL2A` & `FL2B` |
| Excel Online write lock | Single writer per `.xlsx`; up to `6-min` lock; `25 MB` max (`CONFIRMED`) | Zero cross-dataset contention (`Rainfall` & `WaterLevel` write separate workbooks, 48h `IngestDate` retention `< 3 MB`) | `FL2A` `Concurrency = 1`; `FL2B` `Concurrency = 1` |
| SharePoint REST `$batch` | `600 actions / min / connection` (`CONFIRMED`); `$batch` `< 2 MB` | `1` pre-fetch `Get items` (`Top Count = 5000`) + `80`-op `_api/$batch` changesets = `~120 calls / hr` | Strict `%0D%0A` CRLF, `If-Match: *`, `80` ops/batch |
| Power Automate `HTTP` license | Premium connector (`CONFIRMED`) | Unattended production execution requires Power Automate Process (`250,000` actions/day) or Premium owner | Allocate Process license to `FL1` (`PENDING APPROVAL`) |
| End-to-end 16-state cycle | Must complete inside `30 min` surge window | Target `< 12 min` (`REQUIRES VALIDATION` under live Wave 1–3 load) | Asynchronous `FL3` (`200 OK` Step 1) prevents blocking |

---

## 2. Flow 1 (`FL1_FloodTelemetry_Ingest_And_Archive` — Option B Primary) & Always-On `FL1C_DropZone_AutoIngest` (Option C Fallback)

### Option B Preferred Primary (`FL1_FloodTelemetry_Ingest_And_Archive`)
1. **Trigger:** `Recurrence` every `60 minutes` (`30 minutes` during Monsoon Surge; `(UTC+08:00) Kuala Lumpur, Singapore`).
2. **Initialize Variables:**
   - `varIngestRunId` (`String`): `@{guid()}`
   - `varCaptureTimestampUtc` (`String`): `@{utcNow()}`
   - `varUtcStamp` (`String`): `@{formatDateTime(variables('varCaptureTimestampUtc'), 'yyyyMMddTHHmmssZ')}`
   - `varPartitionDate` (`String`): `@{formatDateTime(convertFromUtc(variables('varCaptureTimestampUtc'), 'Singapore Standard Time'), 'yyyy-MM-dd')}`
3. **SharePoint `Get items` (`State_Config`) — `Top Count = 5000`:**
   - Indexed Filter Query with 2-hour `HalfOpen` auto-recovery:
     ```text
     IsEnabled eq 1 and (CircuitBreakerState ne 'Open' or CircuitBreakerOpenedAtUtc lt '@{addHours(utcNow(), -2)}')
     ```
4. **`Apply to each` (`StateRow`) — `Concurrency Control = ON`, `Degree of Parallelism = 1`:**
   - **Order & Stateless SNAT Hygiene (`CONFIRMED` POC header behavior):** `aras-air-data` emits `Set-Cookie: qtrans_front_language=my`, whereas `searchresultrainfall.php` emits none. Power Automate `HTTP` actions rotate regional Azure SNAT egress IPs—**do not replay cookies** across separate `HTTP` calls, and **do not add unnecessary authentication** (`Authentication = None`). Execute **WaterLevel first**, pause `@{rand(4, 9)}` seconds, then execute **Rainfall**.
   - **DLP Static-URI `Switch` on `items('Apply_to_each')?['Title']` (16 explicit cases: `PLS`..`WLP`):**
     - Every `HTTP` action `URI` is a static literal (`https://publicinfobanjir.water.gov.my/...`) verified by Power Platform DLP at design time.
     - **Verified POC Case `JHR` — Water Level HTTP `GET` (`CONFIRMED` 2026-12-13, `200 OK`, `63,205 B`):**
       - Method: `GET`
       - URI: `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=JHR&district=ALL&station=ALL`
       - Authentication: `None`
       - Headers:
         ```json
         {
           "Referer": "https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=JHR&type=NEGERI",
           "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
           "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
           "Accept-Language": "en-US,en;q=0.9,ms;q=0.8",
           "Sec-Fetch-Dest": "document",
           "Sec-Fetch-Mode": "navigate",
           "Sec-Fetch-Site": "same-origin",
           "Upgrade-Insecure-Requests": "1",
           "Cache-Control": "no-cache"
         }
         ```
     - **Jitter Delay:** `Delay` -> `@{rand(4, 9)}` `Seconds`
     - **Verified POC Case `JHR` — Rainfall HTTP `GET` (`CONFIRMED` 2026-12-13, `200 OK`, `82,556 B`):**
       - Method: `GET`
       - URI: `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0`
       - Authentication: `None`
       - Headers: Same navigation headers with `"Referer": "https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=JHR&type=NEGERI"`.
   - **Strict Pre-Parse Telemetry Validation Gate (Do NOT treat every `200` as valid):**
     - **Water Level Gate:**
       ```text
       @and(
         equals(outputs('HTTP_WaterLevel')?['statusCode'], 200),
         contains(string(outputs('HTTP_WaterLevel')?['body']), 'normaltable1'),
         contains(string(outputs('HTTP_WaterLevel')?['body']), 'class=''item''')
       )
       ```
     - **Rainfall Gate:**
       ```text
       @and(
         equals(outputs('HTTP_Rainfall')?['statusCode'], 200),
         contains(string(outputs('HTTP_Rainfall')?['body']), 'normaltable1'),
         contains(string(outputs('HTTP_Rainfall')?['body']), 'data-th=''No''')
       )
       ```
     - If `false`, invoke `FL4_WAF_Retry_And_DeadLetter` (`Retry Policy = None`).
     - If `true`, archive verbatim HTML to `Raw_Telemetry_Snapshots/{Dataset}/{StateCode}/{YYYY-MM-DD}/{Dataset}_{StateCode}_{UtcStamp}_{RunId}.html` and invoke `FL2A` (Rainfall) or `FL2B` (WaterLevel) in parallel (`Retry Policy = None`), passing `rawHtml`, `stateCode`, `ingestRunId`, `rawSnapshotPath`, `captureTimestampUtc`, and `ingestionOption = 'OptionB_HTTP'`.

### Option A Conditional Trigger Variant (Power BI `ExecuteQueries` Bridge)
Used ONLY if Option B `HTTP` connector is prohibited and Power BI PPU/Fabric + outbound web refresh are approved. `FL1` runs after Power BI scheduled refresh, executes `Power BI: Run a query against a dataset` (`EVALUATE 'Stg_WaterLevel'` and `EVALUATE 'Stg_Rainfall'`), strips bracketed column names (`item()?['Stg_WaterLevel[StationKey]']`), and routes to `FL2A`/`FL2B`'s SharePoint `$batch` scope.

### Mandatory Operational Fallback (`FL1C_DropZone_AutoIngest` — Always-On Option C)
`FL1C_DropZone_AutoIngest` runs continuously in `Prod-BCM-FloodTelemetry` alongside `FL1`, requiring zero Maker edits during an Akamai block or HTTP outage:
1. **Trigger:** `SharePoint: When a file is created (properties only)` on **`DropZone_Inbound`** (flat root library, no Purview retention lock).
2. **`Get file content`** using `triggerOutputs()?['body/Identifier']`.
3. **Auto-Detect `DatasetType`:**
   ```text
   @if(or(contains(variables('varHtml'), 'wl-graph'), contains(variables('varHtml'), 'data-th=''wl''')), 'WaterLevel', 'Rainfall')
   ```
4. **Resolve `StateCode` (Graph-Key-First `Stations_Master` Lookup — Safe Against `"No Data"` & Colliding `StationID`s):**
   - *Note:* `searchresultrainfall.php` returns an HTML table fragment with **no `<select>` dropdown**.
   - **Step 4a (Primary — `GraphStationKey`):** Extract the first `stationid=` token from `href` (`split(split(variables('varHtml'), 'stationid=')[1], '''')[0]`), normalize (URL-decode, trim, strip trailing `_`, spaces -> `_`, uppercase), and query `Stations_Master`:
     `GraphStationKey eq '@{variables('varFirstGraphKey')}' and DatasetType eq '@{variables('varDatasetType')}'` (`Top Count = 5000`).
     *(If multiple states ever match `GraphStationKey`, fall back to Step 4b/4c rather than guessing.)*
   - **Step 4b (Secondary — Unique Non-Placeholder `StationID`):** If `GraphStationKey` is absent or returned `!= 1` match, extract the first `<td data-th='Station ID'>` value; if not empty/`No Data`, query `Stations_Master`:
     `StationID eq '@{variables('varFirstStationId')}' and DatasetType eq '@{variables('varDatasetType')}'` (`Top Count = 5000`) and accept ONLY when exact row count `=== 1`.
   - **Step 4c (HTML `<option selected>` Fallback):** For full Water Level pages (brand-new states), extract `<option[^>]*value=['"]([A-Z]{3})['"][^>]*selected`. If still unresolved, archive to `Raw_Telemetry_Snapshots/Quarantine/{YYYY-MM-DD}/`, log `UNEXPECTED_HTML` in `Pipeline_Audit_Log`, delete from `DropZone_Inbound`, and alert Ops.
5. **Archive & Clean Up:** `Create file` in immutable `Raw_Telemetry_Snapshots/{DatasetType}/{StateCode}/{YYYY-MM-DD}/`, **`Delete file`** from non-immutable `DropZone_Inbound`, and call `FL2A` or `FL2B` (`Retry Policy = None`) with `captureTimestampUtc = @{utcNow()}` and `ingestionOption = 'OptionC_DropZone'`.

---

## 3. Flow 2A (`FL2A_Parse_And_Upsert_Rainfall`) & Flow 2B (`FL2B_Parse_And_Upsert_WaterLevel`)

Each dataset uses its own Solution Child Flow (`Concurrency Control = ON`, `Degree of Parallelism = 1`) bound to its dedicated service account (`CR_Excel_RF_Tel`/`CR_SharePoint_RF_Tel` for `FL2A`; `CR_Excel_WL_Tel`/`CR_SharePoint_WL_Tel` for `FL2B`).

### Step-by-Step Actions (Shown for `FL2B` Water Level; `FL2A` Mirrors for Rainfall)
1. **Rate-Limit Guard:** `Delay 4 seconds` before `Run script`.
2. **`Excel Online (Business): Run script` (`CR_Excel_WL_Tel`):**
   - Library: `Excel_Staging_Workbooks` | File: `/FloodTelemetry_WaterLevel_Staging.xlsx` | Script: `parseWaterLevelHtml.ts`
   - Inputs: `rawHtml`, `stateCode`, `ingestRunId`, `rawSnapshotPath`, `captureTimestampUtc`.
   - `Parse JSON` using the strict null-safe schema in `03_OFFICE_SCRIPTS_BLUEPRINT.md` Section 5.
3. **Status Check (`body('Parse_JSON')?['status']`):**
   - If `WAF_BLOCKED`, `UNEXPECTED_HTML`, `SCHEMA_DRIFT`, or `EMPTY_TABLE`, write `Pipeline_Audit_Log` (including `RowsExtracted = 0`, `ErrorDetail = diagnosticMessage`) and terminate.
4. **Reset `State_Config` Circuit Breaker:** `Update item` (`CircuitBreakerState = 'Closed'`, `ConsecutiveFailures = 0`, `LastSuccessUtc = @{triggerBody()?['captureTimestampUtc']}`).
5. **Pre-Fetch Active State Rows (2 SharePoint Calls — `Top Count = 5000`):**
   - `Get items` on `WaterLevel_Readings_Log`:
     - Filter Query: `StateCode eq '@{triggerBody()?['stateCode']}' and IsLatestReading eq 1` (`Top Count = 5000`)
   - `Get items` on `Stations_Master`:
     - Filter Query: `StateCode eq '@{triggerBody()?['stateCode']}' and DatasetType eq 'WaterLevel'` (`Top Count = 5000`)
   - **Key Matching Rule (`StationKey`):** Filter prior active rows and `Stations_Master` entries strictly by **`StationKey`** (`item()?['stationKey']`, e.g., `WL|JHR|G:2626003` or `RF|JHR|G:1932001`), **NEVER** by raw `StationID` (`SUPERSEDED` `concat('WL_', item()?['stationId'])`). This guarantees retries never overwrite distinct stations sharing `1832001`, `2027001`, or `1835001`.
6. **Chunked SharePoint REST `_api/$batch` Upsert (80 Ops/Changeset, CRLF `%0D%0A`, `If-Match: *`):**
   - Build changeset operations for:
     - **Deactivate Prior Active Rows (`IsLatestReading = 0`):** For every `newRow`, find matching prior `IsLatestReading = 1` row where `Prior.StationKey == newRow.stationKey` and `Prior.Title != newRow.compositeKey`, and emit `MERGE _api/web/lists/getbytitle('WaterLevel_Readings_Log')/items({PriorId})` with `If-Match: *` and `X-HTTP-Method: MERGE`. *(Do NOT deactivate prior `IsLatestReading = 1` if `newRows` is empty on an idempotent retry!)*
     - **Insert `newRows` (`IsLatestReading = 1`):** `POST _api/web/lists/getbytitle('WaterLevel_Readings_Log')/items` setting `Title = CompositeKey`, `StationKey`, `StationID`, `GraphStationKey`, `SourceGraphIdRaw`, `IdentityResolutionStatus`, `ReadingTimestampUTC` (converted ISO UTC), `ThresholdAnomalyType`, `ThresholdValidationStatus`, `IsStaleReading`, `ReadingAgeMinutes`, `PruneBucketKey`, etc.
     - **Upsert `Stations_Master` by `StationKey` (`Title`):** `MERGE` existing `Stations_Master` item (`If-Match: *`) or `POST` unseen station with `Title = stationKey`, `CoLocatedSiteKey = @{if(empty(item()?['graphStationKey']), '', concat(item()?['stateCode'], '|', item()?['graphStationKey']))}`, `IdentityResolutionStatus`, `ThresholdAnomalyType`, and verbatim `StationID`.
   - Chunk into groups of **80 operations** (`< 2 MB`) and call `SharePoint: Send an HTTP request to SharePoint` (`_api/$batch`).
   - **Non-Transactional Changeset Response Guard:** Inspect `string(body('Send_HTTP_Batch'))` for `HTTP/1.1 4` or `HTTP/1.1 5` and log any partial `$batch` failure to `Pipeline_Audit_Log`.
7. **Audit Log Entry (`Pipeline_Audit_Log`):**
   - `ExecutionStatus`: `@if(or(greater(body('Parse_JSON')?['rowsQuarantined'], 0), greater(body('Parse_JSON')?['rowsRejectedMalformed'], 0)), 'OK_WITH_WARNINGS', 'OK')`
   - Write all accounting metrics (`RowsExtracted`, `RowsParsed`, `RowsInserted`, `RowsDeduplicated`, `RowsQuarantined`, `RowsRejectedMalformed`), quality counts (`OfflineSensorCount`, `PartialSensorFailureCount`, `ThresholdAnomalyCount`, `StaleReadingCount`, `IdentityCollisionCount`, `MissingSourceIdCount`, `AlertTriggerCount`), `RawSnapshotPath`, and `RejectionSummary` (compact stringified `quarantinedRows` + `rejectedRows`, truncated to 2,000 chars).
8. **Non-Blocking Child Flow Alert Hand-Off (`Retry Policy = None`):**
   - If `greater(length(body('Parse_JSON')?['breachedStations']), 0)` (or `severeRainfallAlerts` in `FL2A`), invoke `FL3_Flood_Threshold_Alerting` (`Retry Policy = None`) passing:
     - `alertsJson` (`String`): `@{string(body('Parse_JSON')?['breachedStations'])}`
     - `datasetType` (`String`): `'WaterLevel'` (or `'Rainfall'`)
     - `stateCode`, `ingestRunId`, `rawSnapshotPath`.

---

## 4. Flow 3: `FL3_Flood_Threshold_Alerting` (Non-Blocking `200 OK` + Identity/Threshold Guards)

### Step-by-Step Actions
1. **Trigger:** `Manually trigger a flow` with Text inputs: `alertsJson`, `datasetType`, `stateCode`, `ingestRunId`, `rawSnapshotPath`.
2. **Step 1 — Immediate `200 OK` Unblock (BEFORE Loop):**
   - `Power Apps: Respond to a PowerApp or flow` with **`Asynchronous response = Off`** returning `accepted = true`.
3. **Parse Stringified Payload:** `Compose_Alerts` -> `@{json(triggerBody()?['alertsJson'])}`.
4. **`Apply to each` (`AlertItem` over `outputs('Compose_Alerts')`):**
   - **Defensive Identity & Threshold Safety Guard:**
     - Skip alerting (and log warning if encountered) when `item()?['identityResolutionStatus']` is `MissingSourceId_GraphFallback` or `Unresolved_Quarantined`, OR when `item()?['alertStatus']` is `ThresholdUncertain` or `NoThreshold`. Prevents unverified/missing IDs or inverted critical thresholds from generating misleading branch-impact alerts.
   - **Normalize Severity (`Alert_Review_Queue` Choice Alignment):**
     ```text
     @if(equals(item()?['rainfallSeverity'], 'VeryHeavy'), 'VeryHeavyRain', if(equals(item()?['rainfallSeverity'], 'Heavy'), 'HeavyRain', item()?['alertStatus']))
     ```
   - **Open-Incident State Deduplication (`Top Count = 5000`, Keyed on `StationKey`):**
     - `varStationKey`: `@{item()?['stationKey']}`
     - `varAlertActiveKey`: `@{item()?['stationKey']}`
     - `varAlertDedupKey`: `@{concat(item()?['stationKey'], '|', item()?['readingTimestampIso'], '|', variables('varNormalizedSeverity'))}`
     - `Get items` on `Alert_Review_Queue`: `AlertActiveKey eq '@{variables('varAlertActiveKey')}' and ReviewStatus ne 'Mitigated-Closed'`, **`Top Count = 5000`**.
     - Decision rule:
       - If open item exists AND severity did NOT escalate AND `LastNotifiedUtc >= addHours(utcNow(), -6)`: **Silently `Update item`** (`MeasuredValue`, `LastUpdatedISO`, `RawSnapshotPath`) and **skip Teams/Outlook**.
       - Else: `Create item` (or `Update item` on escalation) setting `Title = varAlertDedupKey`, `AlertActiveKey = varAlertActiveKey`, `StationKey = varStationKey`, `StationID = item()?['stationId']`, `IdentityResolutionStatus`, `ThresholdAnomalyType`, `LastNotifiedUtc = @{utcNow()}`, `ReviewStatus = 'PendingReview'`.
   - **Enrich Branch & Co-Located Rain (`Top Count = 5000`):**
     - Query `Stations_Master` (`Title eq '@{variables('varStationKey')}'`, `Top Count = 5000`).
     - If `not(empty(item()?['graphStationKey']))`, query `Rainfall_Readings_Log` (`StateCode eq '@{item()?['stateCode']}' and GraphStationKey eq '@{item()?['graphStationKey']}' and IsLatestReading eq 1`, `Top Count = 5000`).
   - **Post Microsoft Teams Adaptive Card v1.4 (Zero Copy-Paste Deep Links):**

```json
{
  "type": "AdaptiveCard",
  "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
  "version": "1.4",
  "body": [
    {
      "type": "Container",
      "style": "@{if(or(equals(variables('varNormalizedSeverity'), 'Danger'), equals(variables('varNormalizedSeverity'), 'VeryHeavyRain')), 'attention', 'warning')}",
      "bleed": true,
      "items": [
        {
          "type": "TextBlock",
          "text": "FLOOD TELEMETRY ALERT: @{toUpper(variables('varNormalizedSeverity'))} — @{item()?['stateCode']}",
          "weight": "Bolder",
          "size": "Medium",
          "wrap": true
        },
        {
          "type": "TextBlock",
          "text": "StationKey @{item()?['stationKey']} | Source ID: @{item()?['stationId']} (@{item()?['stationName']}) | District: @{item()?['district']}",
          "isSubtle": true,
          "wrap": true
        }
      ]
    },
    {
      "type": "FactSet",
      "facts": [
        { "title": "River Basin", "value": "@{coalesce(item()?['mainBasin'], 'N/A')}" },
        { "title": "Measured Reading", "value": "@{if(equals(triggerBody()?['datasetType'], 'WaterLevel'), concat(string(item()?['waterLevelM']), ' m (Danger: ', string(item()?['dangerM']), ' m)'), concat(string(item()?['rain1HrMm']), ' mm/1hr (Midnight: ', coalesce(string(item()?['rainMidnightMm']), 'N/A'), ' mm)'))}" },
        { "title": "Distance to Danger", "value": "@{coalesce(string(item()?['distanceToDangerM']), 'N/A')} m" },
        { "title": "Co-Located Rain (1h)", "value": "@{coalesce(string(variables('varCoLocatedRain1Hr')), 'N/A')} mm (GraphKey: @{coalesce(item()?['graphStationKey'], 'None')})" },
        { "title": "Nearest Bank Facility", "value": "@{coalesce(variables('varNearbyBranch'), 'No Mapped Tier 1-3 Branch')}" },
        { "title": "Identity Resolution", "value": "@{item()?['identityResolutionStatus']}" },
        { "title": "Reading Time (MYT)", "value": "@{item()?['readingTimestampIso']}" }
      ]
    },
    {
      "type": "TextBlock",
      "text": "Stale Reading Notice: Station telemetry timestamp lags capture by @{string(item()?['readingAgeMinutes'])} minutes.",
      "color": "Warning",
      "wrap": true,
      "isVisible": "@{equals(item()?['isStaleReading'], true)}"
    },
    {
      "type": "TextBlock",
      "text": "Data Quality Warning: Upstream threshold anomaly (@{item()?['thresholdAnomalyType']}). Critical tiers evaluated strictly top-down.",
      "color": "Warning",
      "wrap": true,
      "isVisible": "@{equals(item()?['thresholdAnomalyFlag'], true)}"
    }
  ],
  "actions": [
    {
      "type": "Action.OpenUrl",
      "title": "One-Click Verify (Power Apps)",
      "url": "@{concat(parameters('ENV_PowerAppsPlayUrl'), '&alertItemId=', string(variables('varQueueItemId')), '&stationKey=', encodeUriComponent(item()?['stationKey']))}"
    },
    {
      "type": "Action.OpenUrl",
      "title": "Submit Risk Score (Pre-Filled Form)",
      "url": "@{concat(parameters('ENV_VerificationFormUrl'), '&', parameters('ENV_FormQ1_AlertKeyId'), '=', encodeUriComponent(variables('varAlertDedupKey')), '&', parameters('ENV_FormQ2_StationId'), '=', encodeUriComponent(item()?['stationId']))}"
    },
    {
      "type": "Action.OpenUrl",
      "title": "View Immutable Raw HTML Snapshot",
      "url": "@{concat(parameters('ENV_SiteUrl'), item()?['rawSnapshotPath'])}"
    }
  ]
}
```

   - **Outlook Escalation (`Danger` or `VeryHeavyRain` only):** `Send an email (V2)` (`Importance = High`) to `ENV_DutyEmailDistro`.

---

## 5. Flow 4: `FL4_WAF_Retry_And_DeadLetter` (7-Class Failure Taxonomy)

### Purpose
Handle transport failures, timeouts, rate limits, upstream 5xx outages, Akamai `403`/soft-blocks, unexpected non-telemetry HTTP `200` pages, and missing table shells without quarantining valid `200` pages containing Akamai `/_abck` scripts alongside `normaltable1`.

1. **Detection Expression (`Compose_IsWafOrHttpFailure`):**
   ```text
   @or(
     not(equals(outputs('HTTP_Action')?['statusCode'], 200)),
     not(contains(string(outputs('HTTP_Action')?['body']), 'normaltable1')),
     and(
       equals(variables('varDataset'), 'WaterLevel'),
       not(contains(string(outputs('HTTP_Action')?['body']), 'class=''item'''))
     ),
     and(
       equals(variables('varDataset'), 'Rainfall'),
       not(contains(string(outputs('HTTP_Action')?['body']), 'data-th=''No'''))
     )
   )
   ```
2. **Failure Classification (`Compose_FailureClassification` — Distinguishes All 7 Error Types):**
   ```text
   @if(
     empty(outputs('HTTP_Action')?['statusCode']),
     'TIMEOUT',
     if(
       equals(outputs('HTTP_Action')?['statusCode'], 429),
       'RATE_LIMITED',
       if(
         equals(outputs('HTTP_Action')?['statusCode'], 403),
         'WAF_BLOCKED',
         if(
           equals(outputs('HTTP_Action')?['statusCode'], 408),
           'TIMEOUT',
           if(
             greaterOrEquals(int(outputs('HTTP_Action')?['statusCode']), 500),
             'UPSTREAM_SERVER_ERROR',
             if(
               not(equals(outputs('HTTP_Action')?['statusCode'], 200)),
               'RETRY_EXHAUSTED',
               if(
                 contains(string(outputs('HTTP_Action')?['body']), 'normaltable1'),
                 'SCHEMA_DRIFT',
                 if(
                   or(
                     contains(toLower(string(outputs('HTTP_Action')?['body'])), 'access denied'),
                     contains(toLower(string(outputs('HTTP_Action')?['body'])), 'reference #'),
                     contains(toLower(string(outputs('HTTP_Action')?['body'])), '_abck'),
                     contains(toLower(string(outputs('HTTP_Action')?['body'])), 'just a moment')
                   ),
                   'WAF_BLOCKED',
                   'UNEXPECTED_HTML'
                 )
               )
             )
           )
         )
       )
     )
   )
   ```
3. **Safe `Retry-After` Seconds Expression (Handles Missing, Lowercase `retry-after`, and RFC 7231 HTTP-Dates):**
   ```text
   @if(
     and(
       not(empty(coalesce(outputs('HTTP_Action')?['headers']?['Retry-After'], outputs('HTTP_Action')?['headers']?['retry-after']))),
       isInt(string(coalesce(outputs('HTTP_Action')?['headers']?['Retry-After'], outputs('HTTP_Action')?['headers']?['retry-after'])))
     ),
     max(
       int(string(coalesce(outputs('HTTP_Action')?['headers']?['Retry-After'], outputs('HTTP_Action')?['headers']?['retry-after']))),
       variables('varBackoffSeconds')
     ),
     variables('varBackoffSeconds')
   )
   ```
4. **Exponential Jittered Backoff (`Do until`, max 3 retries):** `15 + rand(1, 5)`s -> `45 + rand(3, 10)`s -> `120 + rand(5, 15)`s.
5. **Dead-Letter & Auto-Recovering Circuit Breaker:**
   - Archive offending payload to `Raw_Telemetry_Snapshots/Quarantine/@{variables('varPartitionDate')}/WAF_@{variables('varDataset')}_@{variables('varStateCode')}_@{variables('varUtcStamp')}.html`.
   - Write `Pipeline_Audit_Log` record (`ExecutionStatus = @{outputs('Compose_FailureClassification')}`, `HttpStatusCode`, `ErrorDetail = @{take(string(outputs('HTTP_Action')?['body']), 2000)}`).
   - Increment `State_Config.ConsecutiveFailures`. If `>= 3`, set `CircuitBreakerState = 'Open'` AND `CircuitBreakerOpenedAtUtc = @{utcNow()}`, and notify Ops to use Option C `DropZone_Inbound`.

---

## 6. Flow 5: `FL5_Daily_Rolling_Archive_And_Prune` (12-Hour Schedule, Parallel Self-Healing)

- **Trigger:** `Recurrence` every `12 hours` (`02:15` & `14:15` MYT).
- **Branch A (`Rainfall` via `CR_SharePoint_RF_Tel` & `CR_Excel_RF_Tel`) || Branch B (`WaterLevel` via `CR_SharePoint_WL_Tel` & `CR_Excel_WL_Tel`) in Parallel:**
  1. **SharePoint 3-Day Sliding Lookback Prune (`D-9`, `D-8`, `D-7`):**
     - Loop `varDayOffset` in `[-9, -8, -7]` -> `varExpiredDate = formatDateTime(addDays(convertFromUtc(utcNow(), 'Singapore Standard Time'), item()), 'yyyy-MM-dd')`.
     - Loop 16 states × 6 four-hour buckets (`[0, 1, 2, 3, 4, 5]`):
       - `Get items` using equality filter `PruneBucketKey eq '@{varState}_@{varExpiredDate}_B@{varBucket}' and IsLatestReading eq 0` with **`Top Count = 5000`** (`<= 2,400` items/query).
       - Chunk returned IDs into **80-op `_api/$batch`** `DELETE` changesets (`If-Match: *`, `X-HTTP-Method: DELETE`, `%0D%0A`).
  2. **Excel 48-Hour Buffer Prune (Monotonic `IngestDate`):**
     - Compute `varExcelCutoff = @{formatDateTime(addDays(convertFromUtc(utcNow(), 'Singapore Standard Time'), -2), 'yyyy-MM-dd')}`.
     - Branch A calls `pruneStagingOlderThan48Hours.ts` on `FloodTelemetry_Rainfall_Staging.xlsx` (`tableName = 'tblRainfallReadings'`, `cutoffDate = varExcelCutoff`).
     - Branch B calls `pruneStagingOlderThan48Hours.ts` on `FloodTelemetry_WaterLevel_Staging.xlsx` (`tableName = 'tblWaterLevelReadings'`, `cutoffDate = varExcelCutoff`).
