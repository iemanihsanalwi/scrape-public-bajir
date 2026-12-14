# Guide 04: Power Automate Alerting, WAF Retry & Pruning Flows (`FL3`, `FL4`, `FL5`)

In this guide, you will build the remaining three core flows inside Solution `BCM_FloodTelemetry_Phase1` (`https://make.powerautomate.com`) using **Classic Designer** (**New designer = OFF**).

---

## 1. Flow 3: `FL3_Flood_Threshold_Alerting` (Non-Blocking `200 OK` + Safety Guards)

> **Watch out (Preventing 120-Second Child Flow Timeouts):**
> Power Automate `Run a Child Flow` times out after 120 seconds if the child flow does not answer right away. You MUST place **`Respond to a PowerApp or flow`** as the **very first action** (before any loops, SharePoint queries, or Teams messages) with **`Asynchronous response = Off`**, and set **`Retry Policy = None`** on the `Run a Child Flow` action in `FL2A` and `FL2B`.

Inside Solution `BCM_FloodTelemetry_Phase1`: **+ New -> Automation -> Cloud flow -> Instant**. Name it **`FL3_Flood_Threshold_Alerting`**, select **Manually trigger a flow**, and turn **New designer = OFF**.

### Actions Step-by-Step
1. **Trigger (`Manually trigger a flow`):**
   - Add 5 **Text** inputs: `alertsJson`, `datasetType`, `stateCode`, `ingestRunId`, `rawSnapshotPath`.
2. **Action 1 — Immediate `200 OK` Unblock (BEFORE Any Loop):**
   - **Connector / Action:** `Power Apps` -> **`Respond to a PowerApp or flow`**
   - **Rename action to:** `Respond_Immediate_200OK`
   - Click **+ Add an output** -> **Yes/No** -> Name: `accepted` | Value: Expression `true`
   - Click `...` -> **Settings** -> verify **`Asynchronous response`** is **OFF** -> **Done**.
3. **Action 2 — Parse Stringified Payload:**
   - **Connector / Action:** `Data Operation` -> **`Compose`** -> rename to `Compose_Alerts`
   - **Inputs:** Expression `json(triggerBody()?['text'])` *(pick `alertsJson` inside `json(...)`)*
4. **Action 3 — Loop Over Alerts (`Apply to each`):**
   - Add **`Apply to each`** -> rename to `For_Each_Alert` -> **Select an output from previous steps:** `outputs('Compose_Alerts')`.
   - Inside `For_Each_Alert`, add these actions in exact order:
   - **3a. Defensive Identity & Threshold Safety Guard:**
     - Add **`Condition`** (`Guard_Valid_Identity_And_Threshold`) -> **Edit in advanced mode**:
       ```text
       @and(not(equals(items('For_Each_Alert')?['identityResolutionStatus'], 'MissingSourceId_GraphFallback')), not(equals(items('For_Each_Alert')?['identityResolutionStatus'], 'Unresolved_Quarantined')), not(equals(items('For_Each_Alert')?['alertStatus'], 'ThresholdUncertain')), not(equals(items('For_Each_Alert')?['alertStatus'], 'NoThreshold')))
       ```
     - Leave **If no** empty (or log a warning to `Pipeline_Audit_Log`). Do steps **3b–3f** inside **If yes**:
   - **3b. Normalize Severity (`Alert_Review_Queue` Choice Alignment):**
     - `Data Operation` -> **`Compose`** -> rename to `Compose_NormalizedSeverity`
     - **Inputs (Expression tab):**
       ```text
       if(equals(items('For_Each_Alert')?['rainfallSeverity'], 'VeryHeavy'), 'VeryHeavyRain', if(equals(items('For_Each_Alert')?['rainfallSeverity'], 'Heavy'), 'HeavyRain', items('For_Each_Alert')?['alertStatus']))
       ```
   - **3c. Compute Keys & Enrich Branch / Co-Located Rain (`Top Count = 5000`):**
     - `Compose` (`Compose_StationKey`): Expression `items('For_Each_Alert')?['stationKey']`
     - `Compose` (`Compose_AlertDedupKey`): Expression `concat(items('For_Each_Alert')?['stationKey'], '|', items('For_Each_Alert')?['readingTimestampIso'], '|', outputs('Compose_NormalizedSeverity'))`
     - `SharePoint` -> **`Get items`** (`Get_Open_Incident` on `Alert_Review_Queue`, `CR_SharePoint_WL_Tel`):
       - **Filter Query:** `AlertActiveKey eq '@{outputs('Compose_StationKey')}' and ReviewStatus ne 'Mitigated-Closed'`
       - **Top Count:** `5000`
     - `SharePoint` -> **`Get items`** (`Get_Station_Branch` on `Stations_Master`):
       - **Filter Query:** `Title eq '@{outputs('Compose_StationKey')}'`
       - **Top Count:** `5000`
     - `Compose` (`Compose_NearbyBranch`): Expression `if(greater(length(outputs('Get_Station_Branch')?['body/value']), 0), concat(coalesce(first(outputs('Get_Station_Branch')?['body/value'])?['NearbyBranchCode'], ''), ' ', coalesce(first(outputs('Get_Station_Branch')?['body/value'])?['NearbyBranchName'], '')), '')`
     - `Compose` (`Compose_CoLocatedRain1Hr`): Initialize/compose `null` by default, or if `not(empty(items('For_Each_Alert')?['graphStationKey']))`, query `Rainfall_Readings_Log` (`StateCode eq '@{items('For_Each_Alert')?['stateCode']}' and GraphStationKey eq '@{items('For_Each_Alert')?['graphStationKey']}' and IsLatestReading eq 1`, **`Top Count = 5000`**) and take `first(outputs('Get_CoLocated_RF')?['body/value'])?['Rain1HrMm']`.
   - **3d. Open-Incident Dedup & 6-Hour Notification Cooldown Decision:**
     - Add **`Condition`** (`Check_Open_Incident_Exists`): Expression `greater(length(outputs('Get_Open_Incident')?['body/value']), 0)` **is equal to** `true`.
     - **If yes (Open incident already exists for this `StationKey`):**
       - Check whether severity escalated OR `LastNotifiedUtc < addHours(utcNow(), -6)`:
         ```text
         @and(equals(first(outputs('Get_Open_Incident')?['body/value'])?['Severity']?['Value'], outputs('Compose_NormalizedSeverity')), greaterOrEquals(first(outputs('Get_Open_Incident')?['body/value'])?['LastNotifiedUtc'], addHours(utcNow(), -6)))
         ```
       - **If yes (Within 6-hour cooldown & same severity):** Silently `SharePoint` -> **`Update item`** on `Alert_Review_Queue` updating `MeasuredValue`, `LastUpdatedISO = @{items('For_Each_Alert')?['readingTimestampIso']}`, `RawSnapshotPath = @{triggerBody()?['rawSnapshotPath']}` and **skip Teams/Outlook**!
       - **If no (Escalated or cooldown expired):** `SharePoint` -> **`Update item`** updating `Severity Value = @{outputs('Compose_NormalizedSeverity')}`, `MeasuredValue`, `LastNotifiedUtc = @{utcNow()}`, `LastUpdatedISO`, `RawSnapshotPath`, save its `ID` into `Compose_QueueItemId`, and proceed to **3e–3f**.
     - **If no (Brand-new open incident):**
       - `SharePoint` -> **`Create item`** (`Create_Alert_Queue_Item` on `Alert_Review_Queue`):
         - `Title`: `@{outputs('Compose_AlertDedupKey')}`
         - `AlertActiveKey`: `@{outputs('Compose_StationKey')}`
         - `StationKey`: `@{outputs('Compose_StationKey')}`
         - `DatasetType Value`: `@{triggerBody()?['datasetType']}`
         - `StateCode`: `@{items('For_Each_Alert')?['stateCode']}`
         - `StationID`: `@{items('For_Each_Alert')?['stationId']}`
         - `GraphStationKey`: `@{items('For_Each_Alert')?['graphStationKey']}`
         - `IdentityResolutionStatus Value`: `@{items('For_Each_Alert')?['identityResolutionStatus']}`
         - `StationName`: `@{items('For_Each_Alert')?['stationName']}`
         - `MainBasin`: `@{coalesce(items('For_Each_Alert')?['mainBasin'], 'N/A')}`
         - `NearbyBranchCode`: `@{coalesce(first(outputs('Get_Station_Branch')?['body/value'])?['NearbyBranchCode'], '')}`
         - `Severity Value`: `@{outputs('Compose_NormalizedSeverity')}`
         - `MeasuredValue`: `@{if(equals(triggerBody()?['datasetType'], 'WaterLevel'), items('For_Each_Alert')?['waterLevelM'], items('For_Each_Alert')?['rain1HrMm'])}`
         - `DangerThresholdM`: `@{items('For_Each_Alert')?['dangerM']}`
         - `ThresholdAnomalyType Value`: `@{coalesce(items('For_Each_Alert')?['thresholdAnomalyType'], 'None')}`
         - `CoLocatedRain1HrMm`: `@{outputs('Compose_CoLocatedRain1Hr')}`
         - `PartitionDate`: `@{items('For_Each_Alert')?['partitionDate']}`
         - `ReviewStatus Value`: `PendingReview`
         - `LastNotifiedUtc`: `@{utcNow()}`
         - `LastUpdatedISO`: `@{items('For_Each_Alert')?['readingTimestampIso']}`
         - `RawSnapshotPath`: `@{triggerBody()?['rawSnapshotPath']}`
       - Save `outputs('Create_Alert_Queue_Item')?['body/ID']` into `Compose_QueueItemId` (or a `varQueueItemId` variable).
   - **3e. Post Microsoft Teams Adaptive Card v1.4:**
     - **Connector / Action:** `Microsoft Teams` -> **`Post card in a chat or channel`** *(use `CR_Teams_Tel`)*
     - **Post as:** `Flow bot` | **Post in:** `Channel` -> select your BCM Incident Team & Channel.
     - **Adaptive Card:** Paste this exact JSON from `04_POWER_AUTOMATE_FLOWS.md` (replacing `variables('varNormalizedSeverity')`, `variables('varCoLocatedRain1Hr')`, `variables('varNearbyBranch')`, `variables('varQueueItemId')`, `variables('varAlertDedupKey')` if you used variables, or matching your `Compose` action names):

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
     *(Tip: Because our `Apply to each` is named `For_Each_Alert` and uses `variables(...)`, either declare `varNormalizedSeverity`, `varCoLocatedRain1Hr`, `varNearbyBranch`, `varQueueItemId`, and `varAlertDedupKey` with `Initialize variable` at the top of `FL3` and `Set variable` inside the loop, AND keep `item()?['...']` ONLY if inside a nested scope—or replace `item()?` with `items('For_Each_Alert')?`.)*
   - **3f. Outlook High-Importance Escalation (`Danger` or `VeryHeavyRain` Only):**
     - Add **`Condition`** (`Check_Critical_Email`):
       Expression: `or(equals(variables('varNormalizedSeverity'), 'Danger'), equals(variables('varNormalizedSeverity'), 'VeryHeavyRain'))` **is equal to** `true`.
     - Inside **If yes:** `Office 365 Outlook` -> **`Send an email (V2)`** (`CR_Outlook_Tel`):
       - **To:** `ENV_DutyEmailDistro` (Dynamic content -> Parameters)
       - **Subject:** `[URGENT BCM FLOOD] @{variables('varNormalizedSeverity')} — @{items('For_Each_Alert')?['stateCode']} | @{items('For_Each_Alert')?['stationName']}`
       - **Body:** Include `StationKey`, `StationID`, measured reading, `Nearest Bank Facility`, and the Power Apps & Form deep links.
       - **Show advanced options -> Importance:** **`High`**.

5. **Save & Flow Checker + `Run only users`:**
   - Click **Save** and **Flow checker**.
   - On `FL3`'s Details page -> **Run only users -> Edit**: bind SharePoint (`CR_SharePoint_WL_Tel`), Teams (`CR_Teams_Tel`), and Outlook (`CR_Outlook_Tel`) -> **Save**.
   - Go back to **`FL2A`** and **`FL2B`** Step 10 and wire `Run a Child Flow` -> `FL3_Flood_Threshold_Alerting` (`Retry Policy = None`).

---

## 2. Flow 4: `FL4_WAF_Retry_And_DeadLetter` (7-Class Failure Taxonomy)

`FL4` handles all 7 HTTP/WAF failure classes without blocking valid `200` pages that include Akamai `/_abck` scripts alongside `normaltable1`:

| Class | Detection Rule | Automated Action |
| :--- | :--- | :--- |
| `TIMEOUT` | `statusCode` empty or `408` | Exponential jittered retry (`Do until`, max 3 retries) |
| `RATE_LIMITED` | `statusCode == 429` | Honor `Retry-After` safely via `isInt()` |
| `WAF_BLOCKED` | `statusCode == 403`, or `200` missing `normaltable1` with `access denied`, `reference #`, `_abck`, `just a moment` | Retry; if still blocked, Quarantine + increment `ConsecutiveFailures` (`>= 3` opens Circuit Breaker) + alert Ops for Option C |
| `UPSTREAM_SERVER_ERROR` | `statusCode >= 500` | Retry up to 3 times; dead-letter on failure |
| `RETRY_EXHAUSTED` | Other non-`200` status after retries | Quarantine + audit log + circuit breaker increment |
| `SCHEMA_DRIFT` | `200` has `normaltable1` but missing row markup (`class='item'` or `data-th='No'`) | Quarantine + audit log |
| `UNEXPECTED_HTML` | `200` missing `normaltable1` and missing Akamai markers | Quarantine + audit log |

Inside Solution `BCM_FloodTelemetry_Phase1`: **+ New -> Automation -> Cloud flow -> Instant**. Name it **`FL4_WAF_Retry_And_DeadLetter`**, select **Manually trigger a flow**, and turn **New designer = OFF**.

### Actions Step-by-Step
1. **Trigger (`Manually trigger a flow`):**
   - Add 6 **Text** inputs: `stateCode`, `datasetType`, `ingestRunId`, `partitionDate`, `utcStamp`, `initialStatusCode`, plus a 7th **Text** input `initialBody`.
2. **Initialize Retry Variables:**
   - `varStateCode` (`String`) = `triggerBody()?['text']`
   - `varDataset` (`String`) = `triggerBody()?['text_1']`
   - `varAttempt` (`Integer`) = `0`
   - `varBackoffSeconds` (`Integer`) = `15`
   - `varSucceeded` (`Boolean`) = `false`
   - `varFinalStatusCode` (`String`) = `triggerBody()?['text_5']`
   - `varFinalBody` (`String`) = `triggerBody()?['text_6']`
   - `varFinalClassification` (`String`) = `RETRY_EXHAUSTED`
3. **Action — `Do until` Retry Loop (`Max 3 Retries`):**
   - Click **+ New step** -> `Control` -> **`Do until`**
   - Condition: `@or(equals(variables('varSucceeded'), true), greaterOrEquals(variables('varAttempt'), 3))`
   - Click **Change limits** -> **Count:** `3` | **Timeout:** `PT15M`.
   - Inside `Do until`:
     1. `Increment variable` (`varAttempt` by `1`).
     2. Set jittered backoff `varBackoffSeconds`:
        `if(equals(variables('varAttempt'), 1), add(15, rand(1, 5)), if(equals(variables('varAttempt'), 2), add(45, rand(3, 10)), add(120, rand(5, 15))))`
        *(15+rand(1,5)s -> 45+rand(3,10)s -> 120+rand(5,15)s)*
     3. **`Delay`:** `variables('varBackoffSeconds')` `Second`.
     4. **Static-URI `Switch` to Re-Fetch Safely under Banking DLP:**
        > **Watch out:** Just like `FL1`, do NOT pass a dynamic URL string into `FL4`'s `HTTP` action! Use a `Switch` on `@{concat(variables('varDataset'), '_', variables('varStateCode'))}` with static literal URIs (starting with `WaterLevel_JHR` and `Rainfall_JHR`, and adding the other 15 states before Wave 2/3), each named **`HTTP_Action`** inside its branch (or assigned into `Compose` outputs right after the `Switch` so the expressions below can read `outputs('HTTP_Action')`). Set **Authentication = None** and **Retry Policy = None**.
     5. **`Compose_IsWafOrHttpFailure`** (paste verbatim into Expression tab):
        ```text
        or(not(equals(outputs('HTTP_Action')?['statusCode'], 200)), not(contains(string(outputs('HTTP_Action')?['body']), 'normaltable1')), and(equals(variables('varDataset'), 'WaterLevel'), not(contains(string(outputs('HTTP_Action')?['body']), 'class=''item'''))), and(equals(variables('varDataset'), 'Rainfall'), not(contains(string(outputs('HTTP_Action')?['body']), 'data-th=''No'''))))
        ```
     6. **`Compose_FailureClassification`** (paste verbatim into Expression tab):
        ```text
        if(empty(outputs('HTTP_Action')?['statusCode']), 'TIMEOUT', if(equals(outputs('HTTP_Action')?['statusCode'], 429), 'RATE_LIMITED', if(equals(outputs('HTTP_Action')?['statusCode'], 403), 'WAF_BLOCKED', if(equals(outputs('HTTP_Action')?['statusCode'], 408), 'TIMEOUT', if(greaterOrEquals(int(outputs('HTTP_Action')?['statusCode']), 500), 'UPSTREAM_SERVER_ERROR', if(not(equals(outputs('HTTP_Action')?['statusCode'], 200)), 'RETRY_EXHAUSTED', if(contains(string(outputs('HTTP_Action')?['body']), 'normaltable1'), 'SCHEMA_DRIFT', if(or(contains(toLower(string(outputs('HTTP_Action')?['body'])), 'access denied'), contains(toLower(string(outputs('HTTP_Action')?['body'])), 'reference #'), contains(toLower(string(outputs('HTTP_Action')?['body'])), '_abck'), contains(toLower(string(outputs('HTTP_Action')?['body'])), 'just a moment')), 'WAF_BLOCKED', 'UNEXPECTED_HTML'))))))))
        ```
     7. **Condition (`Check_Retry_Success`):** `outputs('Compose_IsWafOrHttpFailure')` **is equal to** `false`:
        - **If yes:** Set `varSucceeded = true`, archive valid HTML to `Raw_Telemetry_Snapshots`, and run `FL2A` or `FL2B` (`Retry Policy = None`).
        - **If no:**
          - Update `varFinalClassification = outputs('Compose_FailureClassification')`, `varFinalStatusCode = string(outputs('HTTP_Action')?['statusCode'])`, `varFinalBody = string(outputs('HTTP_Action')?['body'])`.
          - If `equals(outputs('Compose_FailureClassification'), 'RATE_LIMITED')`, add **`Delay`** using safe `Retry-After` expression (`isInt()` guard handles RFC 7231 HTTP-dates safely):
            ```text
            if(and(not(empty(coalesce(outputs('HTTP_Action')?['headers']?['Retry-After'], outputs('HTTP_Action')?['headers']?['retry-after']))), isInt(string(coalesce(outputs('HTTP_Action')?['headers']?['Retry-After'], outputs('HTTP_Action')?['headers']?['retry-after'])))), max(int(string(coalesce(outputs('HTTP_Action')?['headers']?['Retry-After'], outputs('HTTP_Action')?['headers']?['retry-after']))), variables('varBackoffSeconds')), variables('varBackoffSeconds'))
            ```
4. **Action — Dead-Letter & Auto-Recovering Circuit Breaker (After `Do until`, ONLY if `varSucceeded` is `false`):**
   - **Condition** (`Check_DeadLetter`): `variables('varSucceeded')` **is equal to** `false`:
     1. **`Create file`** (`Quarantine_Payload`) in `Raw_Telemetry_Snapshots`:
        - **Folder Path:** `/Raw_Telemetry_Snapshots/Quarantine/@{triggerBody()?['text_3']}` *(partitionDate)*
        - **File Name:** `WAF_@{variables('varDataset')}_@{variables('varStateCode')}_@{triggerBody()?['text_4']}.html`
        - **File Content:** `variables('varFinalBody')`
     2. **`Create item`** (`Log_DeadLetter` on `Pipeline_Audit_Log`):
        - `Title`: `@{triggerBody()?['text_2']}_@{variables('varDataset')}_@{variables('varStateCode')}`
        - `IngestRunId`: `@{triggerBody()?['text_2']}`
        - `DatasetType Value`: `@{variables('varDataset')}`
        - `StateCode`: `@{variables('varStateCode')}`
        - `PartitionDate`: `@{triggerBody()?['text_3']}`
        - `IngestionOption Value`: `OptionB_HTTP`
        - `HttpStatusCode`: Expression `if(isInt(variables('varFinalStatusCode')), int(variables('varFinalStatusCode')), 0)`
        - `ExecutionStatus Value`: `@{variables('varFinalClassification')}`
        - `RawSnapshotPath`: `@{outputs('Quarantine_Payload')?['body/Path']}`
        - `ErrorDetail`: Expression `take(variables('varFinalBody'), 2000)`
     3. **`Get items`** (`Get_State_For_Breaker` on `State_Config`): `Title eq '@{variables('varStateCode')}'`, **`Top Count = 5000`**.
     4. **`Compose_NewFailCount`:** Expression `add(coalesce(first(outputs('Get_State_For_Breaker')?['body/value'])?['ConsecutiveFailures'], 0), 1)`.
     5. **`Update item`** (`Update_CircuitBreaker` on `State_Config`):
        - `Id`: Expression `first(outputs('Get_State_For_Breaker')?['body/value'])?['ID']`
        - `ConsecutiveFailures`: `outputs('Compose_NewFailCount')`
        - `CircuitBreakerState Value`: Expression `if(greaterOrEquals(outputs('Compose_NewFailCount'), 3), 'Open', 'Closed')`
        - `CircuitBreakerOpenedAtUtc`: Expression `if(greaterOrEquals(outputs('Compose_NewFailCount'), 3), utcNow(), first(outputs('Get_State_For_Breaker')?['body/value'])?['CircuitBreakerOpenedAtUtc'])`
     6. If `greaterOrEquals(outputs('Compose_NewFailCount'), 3)`: `Microsoft Teams` -> **`Post message in a chat or channel`** (`CR_Teams_Tel`) telling BCM Duty Officers that `StateCode` tripped `CircuitBreakerState = Open` (auto-probes in 2 hours) and to use **Option C `DropZone_Inbound`** in the meantime.
5. **Action — Respond to Parent Flow:**
   - `Power Apps` -> **`Respond to a PowerApp or flow`** -> Text `status` = `@{if(variables('varSucceeded'), 'RECOVERED', variables('varFinalClassification'))}`.
6. **Save, Flow Checker & `Run only users`:** Bind SharePoint & Teams connections on `FL4`, then wire `FL4` into the `If no` branches of `FL1` (`Retry Policy = None`).

---

## 3. Flow 5: `FL5_Daily_Rolling_Archive_And_Prune` (12-Hour Schedule)

> **Watch out (Keep Turned OFF Until Smoke Test Passes!):**
> After saving `FL5_Daily_Rolling_Archive_And_Prune`, click **Turn off** on its Flow Details page. Keep it **OFF** until your `JHR` end-to-end smoke test in Guide 07 passes so you can inspect test rows in SharePoint and Excel without them being pruned unexpectedly.

Inside Solution `BCM_FloodTelemetry_Phase1`: **+ New -> Automation -> Cloud flow -> Scheduled**. Name it **`FL5_Daily_Rolling_Archive_And_Prune`**, set **Interval = `12` `Hour`**, click **Create**, and turn **New designer = OFF**.

### Actions Step-by-Step
1. **Trigger (`Recurrence`):** Set **Time zone** = `(UTC+08:00) Kuala Lumpur, Singapore` and **At these hours** = `2`, `14` | **At these minutes** = `15` (`02:15` & `14:15` MYT).
2. **Initialize Shared Date Variables:**
   - `varExcelCutoff` (`String`): Expression `formatDateTime(addDays(convertFromUtc(utcNow(), 'Singapore Standard Time'), -2), 'yyyy-MM-dd')`
   - `varSitePath` (`String`): Expression `concat('/sites/', last(split(parameters('ENV_SiteUrl'), '/sites/')))`
   - `varCRLF` (`String`): Expression `uriComponentToString('%0D%0A')`
   - `varStateCodes` (`Array`): `["PLS","KDH","PNG","PRK","SEL","WLH","PTJ","NSN","MLK","JHR","PHG","TRG","KEL","SRK","SAB","WLP"]`
   - `varDayOffsets` (`Array`): `[-9, -8, -7]` *(3-day sliding lookback catches missed runs)*
   - `varBuckets` (`Array`): `[0, 1, 2, 3, 4, 5]` *(6 four-hour buckets per day, `<= 2,400` rows/query)*
3. **Create Two Parallel Branches (`+ Add a parallel branch`):**

#### Branch A: Rainfall (`CR_SharePoint_RF_Tel` & `CR_Excel_RF_Tel`)
1. **Excel 48-Hour Buffer Prune:**
   - `Excel Online (Business)` -> **`Run script from SharePoint library`** (`CR_Excel_RF_Tel`)
   - **File:** `/FloodTelemetry_Rainfall_Staging.xlsx` | **Script:** `/Scripts/pruneStagingOlderThan48Hours.osts`
   - `tableName`: `tblRainfallReadings` | `cutoffDate`: `variables('varExcelCutoff')`
2. **SharePoint 3-Day Sliding Prune (`D-9`, `D-8`, `D-7`):**
   - `Apply to each` (`Loop_RF_Days`) over `variables('varDayOffsets')`:
     - `Compose` (`Compose_RF_ExpiredDate`): Expression `formatDateTime(addDays(convertFromUtc(utcNow(), 'Singapore Standard Time'), items('Loop_RF_Days')), 'yyyy-MM-dd')`
     - `Apply to each` (`Loop_RF_States`) over `variables('varStateCodes')`:
       - `Apply to each` (`Loop_RF_Buckets`) over `variables('varBuckets')`:
         1. `SharePoint` -> **`Get items`** (`Get_RF_Expired` on `Rainfall_Readings_Log`, `CR_SharePoint_RF_Tel`):
            - **Filter Query:** `PruneBucketKey eq '@{items('Loop_RF_States')}_@{outputs('Compose_RF_ExpiredDate')}_B@{string(items('Loop_RF_Buckets'))}' and IsLatestReading eq 0`
            - **Top Count:** `5000`
         2. Condition: `greater(length(outputs('Get_RF_Expired')?['body/value']), 0)` -> **If yes**:
            - Build 80-op `_api/$batch` `DELETE` changesets over `range(0, div(add(length(outputs('Get_RF_Expired')?['body/value']), 79), 80))`:
              - Each operation inside the changeset:
                ```text
                @{concat('Content-Type: application/http', variables('varCRLF'), 'Content-Transfer-Encoding: binary', variables('varCRLF'), variables('varCRLF'), 'DELETE ', variables('varSitePath'), '/_api/web/lists/getbytitle(''Rainfall_Readings_Log'')/items(', string(item()?['ID']), ') HTTP/1.1', variables('varCRLF'), 'If-Match: *')}
                ```
              - Send via `SharePoint` -> **`Send an HTTP request to SharePoint`** (`POST`, `_api/$batch`, header `Content-Type: multipart/mixed; boundary="@{outputs('Compose_BatchBoundary')}"`).

#### Branch B: Water Level (`CR_SharePoint_WL_Tel` & `CR_Excel_WL_Tel`)
Mirror Branch A in parallel on the right side:
1. **`Run script from SharePoint library`** (`CR_Excel_WL_Tel`) on `/FloodTelemetry_WaterLevel_Staging.xlsx` -> `pruneStagingOlderThan48Hours.osts` with `tableName = tblWaterLevelReadings` and `cutoffDate = variables('varExcelCutoff')`.
2. **SharePoint 3-Day Sliding Prune:** Same `[-9, -8, -7]` × 16 states × `[0..5]` loop querying `WaterLevel_Readings_Log` (`Top Count = 5000`, `CR_SharePoint_WL_Tel`) and deleting via 80-op `_api/$batch` `DELETE` changesets (`getbytitle('WaterLevel_Readings_Log')`).

**Save, Flow Checker & Turn OFF:** Click **Save** and **Flow checker**, then exit to `FL5`'s Details page and click **Turn off** until Guide 07 is complete.
