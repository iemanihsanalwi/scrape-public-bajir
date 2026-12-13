# Power Automate Cloud Flows Engineering Design

**Solution Name:** `BCM_FloodTelemetry_Phase1` (Managed Solution in `Prod-BCM-FloodTelemetry`)  
**Connection References:** `CR_SharePoint_RF_Tel` (`svc-floodtel-rf`), `CR_SharePoint_WL_Tel` (`svc-floodtel-wl`), `CR_Excel_RF_Tel` (`svc-floodtel-rf`), `CR_Excel_WL_Tel` (`svc-floodtel-wl`), `CR_Teams_Tel`, `CR_Outlook_Tel`, `CR_HTTP_Tel` (Option B only), `CR_PowerBI_Tel` (Option A only)

> **Mandatory Child Flow Governance:**
> 1. In every Solution Child Flow (`FL2A`, `FL2B`, `FL3`, `FL4`), edit **Run only users** and bind every connector from `Provided by run-only user` to its fixed Connection Reference (`CR_*_Tel`).
> 2. Set **`Retry Policy = None`** on every `Run a Child Flow` action so 120s synchronous timeouts never trigger duplicate parallel runs.
> 3. Set **`Top Count = 5000`** on every SharePoint `Get items` action in `FL1`, `FL1C`, `FL2A`, `FL2B`, `FL3`, `FL5`, and Copilot Agent Flows so results never truncate at SharePoint's default `100`-item cap.

---

## 1. Throttling, Throughput & Concurrency Budget (~1,800 Active Stations)

| Limit Dimension | M365 Hard Limit | Actual Architecture Math (16 States, ~1,000 RF + ~800 WL) | Flow Control |
| :--- | :--- | :--- | :--- |
| Office Scripts `Run script` daily | `1,600 / user / day` (resets 00:00 UTC) | Hourly: `384 / acct / day`. 30m Surge: `768 / acct / day` across 2 dedicated accounts (`svc-floodtel-rf` + `svc-floodtel-wl`) = `48%` cap | Separate `FL2A` & `FL2B` using `CR_Excel_RF_Tel` & `CR_Excel_WL_Tel` |
| Office Scripts burst rate | `3 calls / 10 seconds` | `1 call / ~10s` per account | Mandatory `Delay 4 seconds` inside `FL2A` & `FL2B` |
| Excel Online write lock | Single writer per `.xlsx`; `6-min` lock risk; `25 MB` max | Zero cross-dataset contention (`Rainfall` & `WaterLevel` write separate workbooks, 48h retention `< 2 MB`) | `FL2A` `Concurrency = 1`; `FL2B` `Concurrency = 1` |
| SharePoint REST `$batch` | `600 actions / min / connection`; `$batch` `< 2 MB` | `1` pre-fetch `Get items` (`Top Count = 5000`) + `80`-op `_api/$batch` changesets = `~120 calls / hr` total (down from `~9,000/hr`) | Strict `%0D%0A` CRLF, `If-Match: *`, `80` ops/batch |
| End-to-end 16-state cycle | Must complete inside `30 min` surge window | Parallel `FL2A`/`FL2B` parsing + `$batch` upserts complete 16 states in `~6–9 min` | Asynchronous `FL3` (`200 OK` Step 1) prevents blocking |

---

## 2. Flow 1 (`FL1_FloodTelemetry_Ingest_And_Archive`) & Always-On `FL1C_DropZone_AutoIngest`

### Option B Primary Automated (`FL1_FloodTelemetry_Ingest_And_Archive`)
1. **Trigger:** `Recurrence` every `60 minutes` (`30 minutes` during Monsoon Surge; `(UTC+08:00) Kuala Lumpur, Singapore`).
2. **Initialize Variables:**
   - `varIngestRunId` (`String`): `@{guid()}`
   - `varUtcStamp` (`String`): `@{formatDateTime(utcNow(), 'yyyyMMddTHHmmssZ')}`
   - `varPartitionDate` (`String`): `@{formatDateTime(convertFromUtc(utcNow(), 'Singapore Standard Time'), 'yyyy-MM-dd')}`
3. **SharePoint `Get items` (`State_Config`) — `Top Count = 5000`:**
   - Indexed Filter Query with 2-hour `HalfOpen` auto-recovery:
     ```text
     IsEnabled eq 1 and (CircuitBreakerState ne 'Open' or CircuitBreakerOpenedAtUtc lt '@{addHours(utcNow(), -2)}')
     ```
4. **`Apply to each` (`StateRow`) — `Concurrency Control = ON`, `Degree of Parallelism = 1`:**
   - **Order & Stateless SNAT Hygiene:** Power Automate `HTTP` actions rotate regional Azure SNAT egress IPs—**do not replay `Set-Cookie` headers** across separate `HTTP` calls (replaying `_abck`/`bm_sz` from a different egress IP increases Akamai bot scoring). Execute **WaterLevel first** (WordPress page), pause `@{rand(4, 9)}` seconds, then execute **Rainfall**.
   - **DLP Static-URI `Switch` on `items('Apply_to_each')?['Title']` (16 explicit cases: `PLS`..`WLP`):**
     - Every `HTTP` action `URI` is a static literal (`https://publicinfobanjir.water.gov.my/...`) verified by Power Platform DLP at design time.
     - **Example Case `JHR` — Water Level HTTP GET (skips `/index.php/` 301 redirect):**
       - Method: `GET`
       - URI: `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=JHR&district=ALL&station=ALL`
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
     - **Example Case `JHR` — Rainfall HTTP GET:**
       - Method: `GET`
       - URI: `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0`
       - Headers: Same realistic navigation headers with `"Referer": "https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=JHR&type=NEGERI"`.
   - **Pre-Parse WAF Gate:** Evaluate `and(equals(outputs('HTTP_Action')?['statusCode'], 200), contains(string(outputs('HTTP_Action')?['body']), 'normaltable1'))`.
     - If `false`, invoke `FL4_WAF_Retry_And_DeadLetter` (`Retry Policy = None`).
     - If `true`, archive verbatim HTML to `Raw_Telemetry_Snapshots/{Dataset}/{StateCode}/{YYYY-MM-DD}/{Dataset}_{StateCode}_{UtcStamp}_{RunId}.html` and invoke `FL2A` (Rainfall) or `FL2B` (WaterLevel) in parallel (`Retry Policy = None`).

### Option A Trigger Variant (Power BI `ExecuteQueries` Schema Adapter)
When InfoSec selects Option A, `FL1` runs after Power BI scheduled refresh, executes `Power BI: Run a query against a dataset` (`EVALUATE 'Stg_WaterLevel'` and `EVALUATE 'Stg_Rainfall'`), passes the result through a `Select` action stripping bracketed Power BI column names (`item()?['Stg_WaterLevel[StationID]']` -> `stationId`), and routes directly to `FL2A`/`FL2B`'s SharePoint `$batch` upsert scope.

### Always-On `FL1C_DropZone_AutoIngest` (Zero-DLP Option C — Never Toggle Triggers)
`FL1C_DropZone_AutoIngest` runs continuously in `Prod-BCM-FloodTelemetry` alongside `FL1`, requiring zero Maker edits during an Akamai incident:
1. **Trigger:** `SharePoint: When a file is created (properties only)` on **`DropZone_Inbound`** (flat root library, no Purview retention lock).
2. **`Get file content`** using `triggerOutputs()?['body/Identifier']`.
3. **Auto-Detect `DatasetType`:**
   ```text
   @if(or(contains(variables('varHtml'), 'wl-graph'), contains(variables('varHtml'), 'data-th=''wl''')), 'WaterLevel', 'Rainfall')
   ```
4. **Resolve `StateCode` (Primary `Stations_Master` Lookup + Fallback):**
   - *Note:* `searchresultrainfall.php` returns an HTML table fragment with **no `<select>` dropdown**. Resolve `StateCode` primarily from the first parsed station:
   - Extract first `StationID` via regex/split on `<td[^>]*data-th=['"]Station ID['"][^>]*>([^<]+)<\/td>`.
   - Query `Stations_Master`: `SharePoint: Get items` with `Filter Query = StationID eq '@{variables('varFirstStationId')}'`, **`Top Count = 5000`**.
   - If `Stations_Master` returns `0` rows (brand-new station on a full Water Level WordPress page), fall back to extracting `<option[^>]*value=['"]([A-Z]{3})['"][^>]*selected` from the HTML; if still unknown, move file to `Raw_Telemetry_Snapshots/Quarantine/{YYYY-MM-DD}/` and alert Ops.
5. **Archive & Clean Up:** `Create file` in immutable `Raw_Telemetry_Snapshots/{DatasetType}/{StateCode}/{YYYY-MM-DD}/`, **`Delete file`** from non-immutable `DropZone_Inbound`, and call `FL2A` or `FL2B` (`Retry Policy = None`).

---

## 3. Flow 2A (`FL2A_Parse_And_Upsert_Rainfall`) & Flow 2B (`FL2B_Parse_And_Upsert_WaterLevel`)

Each dataset uses its own Solution Child Flow (`Concurrency Control = ON`, `Degree of Parallelism = 1`) bound to its own service account (`CR_Excel_RF_Tel`/`CR_SharePoint_RF_Tel` for `FL2A`; `CR_Excel_WL_Tel`/`CR_SharePoint_WL_Tel` for `FL2B`) so Rainfall and Water Level parse and write in parallel without Excel file-lock contention.

### Step-by-Step Actions (Shown for `FL2B` Water Level; `FL2A` Mirrors for Rainfall)
1. **Rate-Limit Guard:** `Delay 4 seconds` before `Run script`.
2. **`Excel Online (Business): Run script` (`CR_Excel_WL_Tel`):**
   - Library: `Excel_Staging_Workbooks` | File: `/FloodTelemetry_WaterLevel_Staging.xlsx` | Script: `parseWaterLevelHtml.ts`
   - `Parse JSON` using the strict null-safe schema in `03_OFFICE_SCRIPTS_BLUEPRINT.md` Section 5.
3. **Status Check (`body('Parse_JSON')?['status']`):** If `WAF_BLOCKED` or `SCHEMA_DRIFT`, log to `Pipeline_Audit_Log` and terminate.
4. **Reset `State_Config` Circuit Breaker:** `Update item` (`CircuitBreakerState = 'Closed'`, `ConsecutiveFailures = 0`, `LastSuccessUtc = @{utcNow()}`).
5. **Pre-Fetch Active State Rows (1 SharePoint Call — `Top Count = 5000`):**
   - `Get items` on `WaterLevel_Readings_Log`:
     - Filter Query: `StateCode eq '@{triggerBody()?['stateCode']}' and IsLatestReading eq 1`
     - **`Top Count = 5000`**
   - `Get items` on `Stations_Master`:
     - Filter Query: `StateCode eq '@{triggerBody()?['stateCode']}' and DatasetType eq 'WaterLevel'`
     - **`Top Count = 5000`**
   - *(Fixes the literal string bug where a missing `@` caused `WL_{items(...)}`: when filtering single items in `Filter array`, use `@concat('WL_', item()?['stationId'])`.)*
6. **Chunked SharePoint REST `_api/$batch` Upsert (80 Ops/Changeset, CRLF `%0D%0A`, `If-Match: *`):**
   - Build changeset operations for:
     - **Deactivate Prior Active Rows (`IsLatestReading = 0`):** `MERGE _api/web/lists/getbytitle('WaterLevel_Readings_Log')/items({PriorId})` with header `If-Match: *` and `X-HTTP-Method: MERGE`.
     - **Insert `newRows` (`IsLatestReading = 1`):** `POST _api/web/lists/getbytitle('WaterLevel_Readings_Log')/items` including `PruneBucketKey`.
     - **Upsert `Stations_Master`:** `MERGE` existing `StationKey` (`If-Match: *`) or `POST` unseen station.
   - Chunk into groups of **80 operations** (`< 2 MB` payload limit) and call `SharePoint: Send an HTTP request to SharePoint`:
     ```text
     Method: POST
     Uri: _api/$batch
     Headers:
       Content-Type: multipart/mixed; boundary=batch_@{variables('varBatchGuid')}
       Accept: application/json;odata=nometadata
     Body:
     @{join(variables('varBatchLines'), decodeUriComponent('%0D%0A'))}
     ```
   - **Non-Transactional Changeset Response Guard:** Inspect `string(body('Send_HTTP_Batch'))` for `HTTP/1.1 4` or `HTTP/1.1 5` (SharePoint `$batch` does not roll back partial failures). Log any failed sub-operation to `Pipeline_Audit_Log`.
7. **Audit Log Entry:** `Create item` in `Pipeline_Audit_Log` (`ExecutionStatus = 'OK'`, metrics from `Parse JSON`).
8. **Non-Blocking Child Flow Alert Hand-Off (`Retry Policy = None`):**
   - If `greater(length(body('Parse_JSON')?['breachedStations']), 0)`, invoke `FL3_Flood_Threshold_Alerting` (`Retry Policy = None`) passing:
     - `alertsJson` (`String`): `@{string(body('Parse_JSON')?['breachedStations'])}`
     - `datasetType` (`String`): `'WaterLevel'` (or `'Rainfall'` from `FL2A`)
     - `stateCode`, `ingestRunId`, `rawSnapshotPath`.

---

## 4. Flow 3: `FL3_Flood_Threshold_Alerting` (Non-Blocking `200 OK` + Zero-Typing Deep Links)

### Step-by-Step Actions
1. **Trigger:** `Manually trigger a flow` with Text inputs: `alertsJson`, `datasetType`, `stateCode`, `ingestRunId`, `rawSnapshotPath`.
2. **Step 1 — Immediate `200 OK` Unblock (BEFORE Loop):**
   - Action: `Power Apps: Respond to a PowerApp or flow`
   - Settings: **`Asynchronous response = Off`** (returns `200 OK` immediately without `202` Location polling, unblocking `FL2A`/`FL2B` in `< 1s`).
   - Output: `accepted` (`Boolean`) = `true`.
3. **Parse Stringified Payload:** `Compose_Alerts` -> `@{json(triggerBody()?['alertsJson'])}`.
4. **`Apply to each` (`AlertItem` over `outputs('Compose_Alerts')`):**
   - **Normalize Severity (`Alert_Review_Queue` Choice Alignment):**
     ```text
     @if(equals(item()?['rainfallSeverity'], 'VeryHeavy'), 'VeryHeavyRain', if(equals(item()?['rainfallSeverity'], 'Heavy'), 'HeavyRain', item()?['alertStatus']))
     ```
   - **Open-Incident State Deduplication (`Top Count = 5000`):**
     - `varAlertActiveKey`: `@{concat(triggerBody()?['datasetType'], '|', item()?['stationId'])}`
     - `Get items` on `Alert_Review_Queue`: `AlertActiveKey eq '@{variables('varAlertActiveKey')}' and ReviewStatus ne 'Mitigated-Closed'`, **`Top Count = 5000`**.
     - Decision rule:
       - If open item exists AND severity did NOT escalate (`Warning -> Danger` / `HeavyRain -> VeryHeavyRain`) AND `LastNotifiedUtc >= addHours(utcNow(), -6)`: **Silently `Update item`** (`MeasuredValue`, `LastUpdatedISO`, `RawSnapshotPath`) and **skip Teams/Outlook** (eliminates 48x duplicate flood alerts).
       - Else (new incident, escalation, or `>= 6h` reminder): `Create item` (or `Update item` on escalation) setting `LastNotifiedUtc = @{utcNow()}`, `StationKey = @{concat(if(equals(triggerBody()?['datasetType'],'Rainfall'),'RF_','WL_'), item()?['stationId'])}`, `AlertActiveKey`, and `ReviewStatus = 'PendingReview'`.
   - **Enrich Branch & Co-Located Rain (`Top Count = 5000`):**
     - Query `Stations_Master` (`Title eq '@{variables('varStationKey')}'`, `Top Count = 5000`).
     - Query `Rainfall_Readings_Log` (`GraphStationKey eq '@{item()?['graphStationKey']}' and IsLatestReading eq 1`, `Top Count = 5000`).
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
          "text": "Station @{item()?['stationId']} (@{item()?['stationName']}) | District: @{item()?['district']}",
          "isSubtle": true,
          "wrap": true
        }
      ]
    },
    {
      "type": "FactSet",
      "facts": [
        { "title": "River Basin", "value": "@{coalesce(item()?['mainBasin'], 'N/A')}" },
        { "title": "Measured Reading", "value": "@{if(equals(triggerBody()?['datasetType'], 'WaterLevel'), concat(string(item()?['waterLevelM']), ' m (Danger: ', string(item()?['dangerM']), ' m)'), concat(string(item()?['rain1HrMm']), ' mm/1hr'))}" },
        { "title": "Distance to Danger", "value": "@{coalesce(string(item()?['distanceToDangerM']), 'N/A')} m" },
        { "title": "Co-Located Rain (1h)", "value": "@{coalesce(string(variables('varCoLocatedRain1Hr')), 'N/A')} mm (Key: @{item()?['graphStationKey']})" },
        { "title": "Nearest Bank Facility", "value": "@{coalesce(variables('varNearbyBranch'), 'No Mapped Tier 1-3 Branch')}" },
        { "title": "Reading Time (MYT)", "value": "@{item()?['readingTimestampIso']}" }
      ]
    },
    {
      "type": "TextBlock",
      "text": "Data Quality Warning: Upstream threshold anomaly detected (e.g., Normal > Danger). Alert evaluated strictly top-down.",
      "color": "Warning",
      "wrap": true,
      "isVisible": "@{equals(item()?['thresholdAnomalyFlag'], true)}"
    }
  ],
  "actions": [
    {
      "type": "Action.OpenUrl",
      "title": "One-Click Verify (Power Apps)",
      "url": "@{concat(parameters('ENV_PowerAppsPlayUrl'), '&alertItemId=', string(variables('varQueueItemId')), '&stationId=', encodeUriComponent(item()?['stationId']))}"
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

   - **Outlook Escalation (`Danger` or `VeryHeavyRain` only):** `Send an email (V2)` (`Importance = High`) to `ENV_DutyEmailDistro`. *(Zero blocking synchronous Approval loops.)*

---

## 5. Flow 4: `FL4_WAF_Retry_And_DeadLetter`

### Purpose
Handle Akamai `403`/`429`/`503` transport failures AND HTTP `200` soft-block interstitial pages without quarantining valid `200` pages containing Akamai `/_abck` scripts alongside `normaltable1`.

1. **Detection Expression (`Compose_IsWafOrHttpFailure`):**
   ```text
   @or(
     not(equals(outputs('HTTP_Action')?['statusCode'], 200)),
     not(contains(string(outputs('HTTP_Action')?['body']), 'normaltable1'))
   )
   ```
2. **Failure Classification (`Compose_FailureClassification`):**
   ```text
   @if(
     not(equals(outputs('HTTP_Action')?['statusCode'], 200)),
     if(or(equals(outputs('HTTP_Action')?['statusCode'], 403), equals(outputs('HTTP_Action')?['statusCode'], 429)), 'WAF_BLOCKED', 'RETRY_EXHAUSTED'),
     if(
       or(
         contains(toLower(string(outputs('HTTP_Action')?['body'])), 'access denied'),
         contains(toLower(string(outputs('HTTP_Action')?['body'])), 'reference #'),
         contains(toLower(string(outputs('HTTP_Action')?['body'])), '_abck'),
         contains(toLower(string(outputs('HTTP_Action')?['body'])), 'just a moment')
       ),
       'WAF_BLOCKED',
       'SCHEMA_DRIFT'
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
   - Write `Pipeline_Audit_Log` record (`ExecutionStatus = @{outputs('Compose_FailureClassification')}`, `ErrorDetail = @{take(string(outputs('HTTP_Action')?['body']), 2000)}`).
   - Increment `State_Config.ConsecutiveFailures`. If `>= 3`, set `CircuitBreakerState = 'Open'` AND **`CircuitBreakerOpenedAtUtc = @{utcNow()}`** (allowing Flow 1 to probe `HalfOpen` automatically after 2 hours), and notify Ops to drop browser-saved HTML into `DropZone_Inbound`.

---

## 6. Flow 5: `FL5_Daily_Rolling_Archive_And_Prune` (12-Hour Schedule, Parallel Self-Healing)

- **Trigger:** `Recurrence` every `12 hours` (`02:15` & `14:15` MYT).
- **Branch A (`Rainfall` via `CR_SharePoint_RF_Tel` & `CR_Excel_RF_Tel`) || Branch B (`WaterLevel` via `CR_SharePoint_WL_Tel` & `CR_Excel_WL_Tel`) in Parallel:**
  1. **SharePoint 3-Day Sliding Lookback Prune (`D-9`, `D-8`, `D-7`):**
     - Loop `varDayOffset` in `[-9, -8, -7]` -> `varExpiredDate = formatDateTime(addDays(convertFromUtc(utcNow(), 'Singapore Standard Time'), item()), 'yyyy-MM-dd')}` (ensures missed nightly runs self-heal automatically).
     - Loop 16 states × 6 four-hour buckets (`[0, 1, 2, 3, 4, 5]`):
       - `Get items` using equality filter `PruneBucketKey eq '@{varState}_@{varExpiredDate}_B@{varBucket}' and IsLatestReading eq 0` with **`Top Count = 5000`** (`<= 2,400` items/query even on Sarawak 30-min surge—zero LVT errors).
       - Chunk returned IDs into **80-op `_api/$batch`** `DELETE` changesets (`If-Match: *`, `X-HTTP-Method: DELETE`, `%0D%0A` line endings).
  2. **Excel 48-Hour Buffer Prune:**
     - Compute `varExcelCutoff = @{formatDateTime(addDays(convertFromUtc(utcNow(), 'Singapore Standard Time'), -2), 'yyyy-MM-dd')}`.
     - Branch A calls `pruneStagingOlderThan48Hours.ts` on `FloodTelemetry_Rainfall_Staging.xlsx` (`tableName = 'tblRainfallReadings'`) via `CR_Excel_RF_Tel`.
     - Branch B calls `pruneStagingOlderThan48Hours.ts` on `FloodTelemetry_WaterLevel_Staging.xlsx` (`tableName = 'tblWaterLevelReadings'`) via `CR_Excel_WL_Tel`.
