# Guide 05: Copilot Studio Agent, Microsoft Forms & Power Apps Workbench

In this guide, you will build the zero-copy-paste verification tools (Microsoft Form + intake flow + Power Apps Canvas app) and the SharePoint-grounded **BCM Flood Risk Advisor** agent in Copilot Studio.

---

## 1. Microsoft Form: `BCM Flood Event Verification & Risk Score`

Duty analysts never type `{CanonicalStationKey}|{TimestampISO}|{Severity}` or leading-zero IDs like `0200012` by hand—`FL3`'s Teams card pre-fills Questions 1 and 2 via URL parameters.

### Step 1A: Create the 5-Question Form
1. Open `https://forms.office.com` -> click **New Form**.
2. Set Title to **`BCM Flood Event Verification & Risk Score`**.
3. Add these exact **5 questions** in order:

| Question # | Field Label | Input Type | Options / Settings |
| :--- | :--- | :--- | :--- |
| `1` | `Alert Dedup Key (Title)` | **Text** (Short answer) | Required = **On** *(pre-filled via URL)* |
| `2` | `Verified Station ID` | **Text** (Short answer) | Required = **On** *(pre-filled via URL; do NOT enable Number restriction so leading zeros and `0340761WL` stay text)* |
| `3` | `Visual / Ground Verification` | **Choice** | Required = **On**; Options (exact text):<br>- `Confirmed Flooding / Access Blocked`<br>- `Rising Water - Branch Open`<br>- `False Positive / Sensor Anomaly`<br>- `Resolved - Water Receding` |
| `4` | `Composite Operational Risk Score` | **Rating** (`1`–`5`, Number or Star) | Levels = `5`; Required = **On** |
| `5` | `Branch & ATM Access Notes` | **Text** (**Long answer = On**) | Required = **Off** (instruct analysts in Subtitle: *"Mandatory if Risk Score >= 3"*) |

### Reference: Composite Flood-Risk Scoring Rubric (`1`–`5`)
Include this rubric in the Form Subtitle or Teams channel wiki so officers score consistently:
- **`1` (Negligible):** `Alert` status or `Moderate` rain (`11–29 mm/hr`); no branch road impact -> Log in `Alert_Review_Queue`; continue hourly polling.
- **`2` (Watch):** `Warning` level (`DistanceToDangerM > 0.30 m`) or `HeavyRain` (`30–59 mm/hr`) -> Notify Branch Manager; verify generator fuel & sandbags.
- **`3` (Elevated):** `Warning` (`<= 0.30 m` to Danger) or `VeryHeavyRain` (`>= 60 mm/hr`); minor road pooling -> Activate regional cash-in-transit reroute standby.
- **`4` (Severe):** `Danger` level exceeded (`DistanceToDangerM <= 0`) within 5 km of Tier 2/3 branch -> Suspend cash delivery; prepare branch closure notice.
- **`5` (Critical):** `Danger` level exceeded threatening Tier 1 HQ / Data Center / Cash Hub -> Trigger BCM Crisis Command & Core Banking DR failover check.

### Step 1B: Lock Internal Sharing & Extract Pre-Filled URL Parameters
1. Click **Collect responses** (top-right):
   - Select **Specific people in my organization can respond** -> enter **`SG-FloodTel-BCM-Analysts`** (and `SG-FloodTel-Admins` for testing).
   - Ensure **Record name** is checked automatically.
2. Click the **`...` (More form settings)** menu (top-right) -> **Collaborate or Duplicate** -> no, look under `...` -> **Get pre-filled URL**:
   - Type `TESTKEY` into Question 1 (`Alert Dedup Key (Title)`).
   - Type `TESTID` into Question 2 (`Verified Station ID`).
   - Click **Get Prefilled Link** -> **Copy link**.
3. Paste the copied link into Notepad to inspect it. It will look like:
   `https://forms.office.com/Pages/ResponsePage.aspx?id=ABCD1234...&r1111111111111111=TESTKEY&r2222222222222222=TESTID`
4. Split out these 3 Environment Variable values and update them in Solution **`BCM_FloodTelemetry_Phase1`** (`make.powerautomate.com` -> Solutions -> `BCM_FloodTelemetry_Phase1` -> Environment Variables):
   - **`ENV_VerificationFormUrl`**: Everything before `&r111...` (e.g., `https://forms.office.com/Pages/ResponsePage.aspx?id=ABCD1234...`)
   - **`ENV_FormQ1_AlertKeyId`**: The exact `r...` parameter name for Question 1 (e.g., `r1111111111111111`)
   - **`ENV_FormQ2_StationId`**: The exact `r...` parameter name for Question 2 (e.g., `r2222222222222222`)

---

## 2. Intake Flow: `FL_Forms_Alert_Verification`

Inside Solution `BCM_FloodTelemetry_Phase1`: **+ New -> Automation -> Cloud flow -> Automated**. Name it **`FL_Forms_Alert_Verification`**, select **When a new response is submitted**, and turn **New designer = OFF**.

1. **Trigger:** `Microsoft Forms` -> **`When a new response is submitted`** -> Form Id: `BCM Flood Event Verification & Risk Score`.
2. **Action — Get Response Details:**
   - `Microsoft Forms` -> **`Get response details`** -> Form Id: `BCM Flood Event Verification & Risk Score`, Response Id: `triggerOutputs()?['body/resourceData/responseId']`.
3. **Action — Role Guard (`SG-FloodTel-BCM-Analysts`):**
   - `Office 365 Groups` -> **`Check member groups V2`** (or `Azure AD` -> `Check group membership`):
     - **User Principal Name or ID:** Dynamic content `Responder's Email` from `Get response details`
     - **Group IDs:** Enter the Entra ID Object GUID of `SG-FloodTel-BCM-Analysts` (ask your M365 admin or check Entra Portal -> Groups).
   - Add **`Condition`** (`Verify_Analyst_Group`): Expression `greater(length(body('Check_member_groups_V2')?['value']), 0)` **is equal to** `true`.
   - In **If no:** `Control` -> **`Terminate`** (`Failed`, `Unauthorized responder`).
4. **Action — Look Up Alert Row in `Alert_Review_Queue` (`Top Count = 5000`):**
   - Inside **If yes:** `SharePoint` -> **`Get items`** (`Get_Alert_By_DedupKey` on `Alert_Review_Queue`, `CR_SharePoint_WL_Tel`):
     - **Filter Query:** `Title eq '@{outputs('Get_response_details')?['body/r...']}'`
       *(Click between the single quotes `'...'` and select **`Alert Dedup Key (Title)`** from Dynamic Content under `Get response details` instead of typing the placeholder `r_AlertKey`.)*
     - **Top Count:** `5000`
5. **Action — Map Form Choice to SharePoint `ReviewStatus` & Update Item:**
   - Add `Compose` (`Compose_MappedReviewStatus`) using Expression:
     *(Maps Question 3 choices to `Alert_Review_Queue`'s exact `ReviewStatus` Choice values: `Confirmed Flooding / Access Blocked` -> `Approved-Escalated`, `Rising Water - Branch Open` -> `PendingReview`, `False Positive / Sensor Anomaly` -> `Verified-FalsePositive`, `Resolved - Water Receding` -> `Mitigated-Closed`.)*
     Pick Question 3 from Dynamic Content inside `if(equals(..., 'Confirmed Flooding / Access Blocked'), 'Approved-Escalated', if(equals(..., 'False Positive / Sensor Anomaly'), 'Verified-FalsePositive', if(equals(..., 'Resolved - Water Receding'), 'Mitigated-Closed', 'PendingReview')))`.
   - `SharePoint` -> **`Update item`** (`Update_Alert_Review` on `Alert_Review_Queue`):
     - **Id:** Expression `first(outputs('Get_Alert_By_DedupKey')?['body/value'])?['ID']`
     - **Title:** `@{first(outputs('Get_Alert_By_DedupKey')?['body/value'])?['Title']}`
     - **ReviewStatus Value:** `outputs('Compose_MappedReviewStatus')`
     - **AnalystRiskScore:** Expression `int(outputs('Get_response_details')?['body/r_Q4_ID'])` *(pick Question 4 from Dynamic content inside `int(...)`)*
     - **AnalystComments:** *(pick Question 5 from Dynamic content)*
     - **ReviewedBy Claims:** `i:0#.f|membership|@{outputs('Get_response_details')?['body/responder']}` *(pick `Responder's Email`)*
     - **ReviewedAtUtc:** Expression `utcNow()`
6. **Action — Teams Confirmation Reply:**
   - `Microsoft Teams` -> **`Post message in a chat or channel`** (`CR_Teams_Tel`) confirming the `StationKey`, mapped `ReviewStatus`, `AnalystRiskScore`, and `Responder's Email` in your BCM Incident Channel.
7. **Save & Flow Checker:** Click **Save** and verify `0 Errors`.

---

## 3. Power Apps Canvas Verification Workbench (`make.powerapps.com`)

1. Open `https://make.powerapps.com` -> switch to `Prod-BCM-FloodTelemetry` (or open Solution **`BCM_FloodTelemetry_Phase1`** -> **+ New -> App -> Canvas app**).
2. Name the app **`BCM_Alert_Verification_Workbench`**, select **Tablet** (or **Phone** for mobile duty officers), and click **Create**.
3. **Add Data Sources:** Left menu -> **Data** (cylinder icon) -> **+ Add data** -> search **SharePoint** -> connect to `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` -> check **`Alert_Review_Queue`** and **`Stations_Master`** -> **Connect**.
4. **Paste Deep-Link Handler (`App.OnStart`):**
   - In the left **Tree view**, click **`App`** -> top-left property dropdown -> select **`OnStart`**.
   - Paste this exact Power Fx code from `05_COPILOT_STUDIO_AND_FORMS.md`:
```powerfx
Set(varSelectedAlert, LookUp(Alert_Review_Queue, ID = Value(Param("alertItemId"))));
Set(varSelectedStation, LookUp(Stations_Master, Title = Coalesce(varSelectedAlert.StationKey, Param("stationKey"))));
```
5. **Build the 2-Tap Verification Screen (`Screen1`):**
   - Add a **Header Label** (`Text = "BCM Alert Verification: " & varSelectedAlert.StationName`).
   - Add **Labels** showing:
     - `StationKey: ` `varSelectedAlert.StationKey`
     - `StationID (Verbatim): ` `varSelectedAlert.StationID`
     - `Identity Status: ` `varSelectedAlert.IdentityResolutionStatus.Value`
     - `Threshold Anomaly: ` `varSelectedAlert.ThresholdAnomalyType.Value`
     - `Nearest Branch: ` `varSelectedStation.NearbyBranchCode & " - " & varSelectedStation.NearbyBranchName`
   - Add **Dropdown** (`ddReviewStatus`) -> **Items:** `["PendingReview", "Approved-Escalated", "Verified-FalsePositive", "Mitigated-Closed"]` -> **Default:** `varSelectedAlert.ReviewStatus.Value`.
   - Add **Slider** or **Dropdown** (`ddRiskScore`) -> **Items:** `[1, 2, 3, 4, 5]` -> **Default:** `Coalesce(varSelectedAlert.AnalystRiskScore, 1)`.
   - Add **Text input** (`txtComments`) -> **Mode:** `TextMode.MultiLine` -> **Default:** `varSelectedAlert.AnalystComments`.
   - Add **Button** (`btnSubmit`, **Text = "Submit Verification"**) -> **`OnSelect`:**
```powerfx
Patch(
    Alert_Review_Queue,
    varSelectedAlert,
    {
        ReviewStatus: { Value: ddReviewStatus.Selected.Value },
        AnalystRiskScore: ddRiskScore.Selected.Value,
        AnalystComments: txtComments.Text,
        ReviewedAtUtc: Now()
    }
);
Notify("Alert verification saved to SharePoint.", NotificationType.Success);
```
6. **Save, Publish & Copy Play URL:**
   - Click **Save** -> **Publish** -> **Publish this version**.
   - Share the app with **`SG-FloodTel-BCM-Analysts`** (User) and **`SG-FloodTel-Admins`** (Co-owner).
   - Open the App **Details** page (`make.powerapps.com` -> Apps -> `...` -> **Details**) -> copy the **Web link** (e.g., `https://apps.powerapps.com/play/e/.../a/...?tenantId=...`).
   - Go to Solution `BCM_FloodTelemetry_Phase1` -> update **`ENV_PowerAppsPlayUrl`** with that exact Play URL (make sure it contains `?tenantId=...` so `FL3`'s `&alertItemId=...&stationKey=...` appends cleanly!).

---

## 4. Copilot Studio Agent: `BCM Flood Risk Advisor` (`GATE-04`)

### Step 4A: Create & Harden Security Settings
1. Open `https://copilotstudio.microsoft.com` -> select environment `Prod-BCM-FloodTelemetry`.
2. Click **Create** (or **Agents -> + New agent**) -> **Skip to configure** (or create blank agent) -> Name: **`BCM Flood Risk Advisor`** -> **Create**.
3. **Configure Authentication & Access (`GATE-04`):**
   - Click **Settings** (top-right) -> **Security** -> **Authentication** -> select **`Authenticate with Microsoft`** (Entra ID OBO — enforces SharePoint permissions automatically). Click **Save**.
   - Under **Settings -> Security -> Sharing**, restrict access exclusively to **`SG-FloodTel-BCM-Analysts`**, **`SG-FloodTel-Admins`**, and **`SG-FloodTel-ExecReadOnly`**.
4. **Disable Ungrounded Knowledge & Web Search:**
   - Go to **Overview** (or **Settings -> Generative AI**):
     - Turn **General knowledge** (Allow the AI to use its own general knowledge) = **OFF**.
     - Turn **Web search** = **OFF**.
     - Turn **Orchestration** (Generative orchestration) = **ON** (so Copilot invokes your 4 Agent Flow tools dynamically based on user questions).

### Step 4B: Paste Verbatim System Instructions
On the agent's **Overview** page -> **Instructions** -> click **Edit** -> paste this **exact** text from `05_COPILOT_STUDIO_AND_FORMS.md` -> **Save**:

```text
You are the BCM Flood Risk Advisor for Corporate Banking Business Continuity Management.
Answer ONLY using structured telemetry returned by your approved SharePoint Agent Flow tools.
Never invent station IDs, station keys, water levels, rainfall figures, thresholds, or branch impacts.

STATE CODE MAPPING (ALWAYS translate user state/territory names to exact 3-letter codes):
PLS=Perlis, KDH=Kedah, PNG=Pulau Pinang (Penang), PRK=Perak, SEL=Selangor,
WLH=WP Kuala Lumpur (KL), PTJ=WP Putrajaya, NSN=Negeri Sembilan, MLK=Melaka,
JHR=Johor, PHG=Pahang, TRG=Terengganu, KEL=Kelantan, SRK=Sarawak, SAB=Sabah, WLP=WP Labuan.
Regional shortcuts: "Klang Valley" = "SEL,WLH,PTJ"; "East Coast" = "KEL,TRG,PHG"; "Nationwide" = "ALL".

EMPTY RESULTS VS. PIPELINE OUTAGE:
- If QueryActiveFloodAlerts or QueryHeavyRainfallStations returns 0 rows AND CheckPipelineHealth shows CircuitBreakerState = 'Closed' with recent LastSuccessUtc, state clearly that NO stations currently meet Warning/Danger or Heavy Rain criteria for the requested scope (do NOT claim telemetry is unavailable).
- Only report telemetry outage and recommend Option C DropZone_Inbound fallback when CircuitBreakerState = 'Open' or LastSuccessUtc is older than 120 minutes.

IDENTITY, DATA-QUALITY & MISSING-VALUE RULES:
1. Always preserve StationID verbatim as exact text (including leading zeros such as 0200012 and alphanumeric IDs such as 0340761WL or "No Data").
2. Because distinct physical stations can share the same source StationID (e.g., 1832001, 2027001, 1835001), ALWAYS distinguish stations using StationKey alongside StationID and StationName.
3. If IdentityResolutionStatus is 'MissingSourceId_GraphFallback' or 'CollisionDisambiguatedByGraph', explicitly report the IdentityResolutionStatus and GraphStationKey. Do NOT infer branch operational risk for 'MissingSourceId_GraphFallback' stations unless NearbyBranchCode is verified.
4. Distinguish unavailable or unconfigured states from Normal or 0.00 readings:
   - Never report 'Offline', 'Unavailable', 'NoThreshold', or 'ThresholdUncertain' as 'Normal' or '0 mm'.
   - If RainfallSeverity = 'Unavailable' (1-hour rainfall null while midnight/other metrics exist) or HasPartialSensorFailure = true, report the partial sensor state explicitly.
   - If AlertStatus = 'NoThreshold' or 'ThresholdUncertain', state that threshold evaluation is unavailable/uncertain and requires human verification; do not make unsupported operational-risk claims.
   - If ThresholdAnomalyFlag = true and ThresholdAnomalyType = 'NormalOutOfOrder', note that upstream Normal threshold is inconsistent and critical tiers were evaluated top-down.
   - If IsStaleReading = true, warn that the station reading timestamp lags capture by ReadingAgeMinutes minutes.

REQUIRED CITATION FIELDS FOR EVERY STATION CITED:
1. StationKey, verbatim StationID, and StationName (District, StateCode)
2. AlertStatus or RainfallSeverity, measured value(s), and any DataQualityStatus / ThresholdAnomalyType / IsStaleReading warning
3. ReadingTimestampISO (+08:00)
4. RawSnapshotPath evidence reference
```

### Step 4C: Build the 4 Deterministic Agent Flow Tools
> **Watch out:** Every single SharePoint `Get items` action inside these 4 Agent Flows MUST set **`Top Count = 5000`**, otherwise SharePoint silently stops at 100 rows. Also keep each Agent Flow's connection using the signed-in Copilot user (`Provided by run-only user` or OBO) so Entra ID SharePoint security trimming works per `GATE-04`.

In Copilot Studio -> **Tools** (or **Actions**) -> **+ Add a tool** -> **New tool -> Agent flow** (or build a Power Automate flow with **When Copilot Studio calls a flow** / **Respond to Copilot**):

1. **Tool 1: `QueryActiveFloodAlerts`**
   - **Description:** `Returns active Danger, Warning, or ThresholdUncertain water level stations with co-located 1-hour rainfall, quality flags, and raw snapshot paths.`
   - **Inputs (Text):** `stateCodesCsv` (optional, default `"ALL"`), `basinKeyword` (optional, default `""`).
   - **Actions:**
     1. `SharePoint` -> **`Get items`** on `WaterLevel_Readings_Log`:
        - **Filter Query:** `IsLatestReading eq 1 and (AlertStatus eq 'Danger' or AlertStatus eq 'Warning' or AlertStatus eq 'ThresholdUncertain')`
        - **Top Count:** `5000`
     2. `Data Operation` -> **`Filter array`**: keep items matching `stateCodesCsv` (when not `"ALL"`) AND `contains(toLower(coalesce(item()?['MainBasin'], '')), toLower(triggerBody()?['basinKeyword']))`.
     3. Loop over filtered rows: if `not(empty(item()?['GraphStationKey']))`, query `Rainfall_Readings_Log` (`StateCode eq '@{item()?['StateCode']}' and GraphStationKey eq '@{item()?['GraphStationKey']}' and IsLatestReading eq 1`, **`Top Count = 5000`**) to enrich `CoLocatedRain1HrMm`.
     4. Return JSON array with exact fields: `StationKey`, `StationID`, `StationName`, `StateCode`, `District`, `MainBasin`, `IdentityResolutionStatus`, `WaterLevelM`, `DangerM`, `DistanceToDangerM`, `CoLocatedRain1HrMm`, `AlertStatus`, `ThresholdAnomalyFlag`, `ThresholdAnomalyType`, `ThresholdValidationStatus`, `IsStaleReading`, `ReadingAgeMinutes`, `ReadingTimestampISO`, `RawSnapshotPath`, `GraphStationKey`.
   - Add to Copilot Studio and click **Save**.

2. **Tool 2: `QueryBranchFloodExposure`**
   - **Description:** `Cross-references breached water-level stations with mapped corporate bank branches in Stations_Master by StationKey and open incidents in Alert_Review_Queue.`
   - **Inputs (Text):** `stateCodesCsv` (optional, default `"ALL"`).
   - **Actions:**
     1. `SharePoint` -> **`Get items`** on `WaterLevel_Readings_Log`: `IsLatestReading eq 1 and (AlertStatus eq 'Danger' or AlertStatus eq 'Warning')` (**`Top Count = 5000`**).
     2. `SharePoint` -> **`Get items`** on `Stations_Master`: `BranchCriticality ne 'None'` (**`Top Count = 5000`**).
     3. `SharePoint` -> **`Get items`** on `Alert_Review_Queue`: `ReviewStatus ne 'Mitigated-Closed'` (**`Top Count = 5000`**).
     4. Join in memory strictly on **`StationKey`** (`Stations_Master.Title == WaterLevel.StationKey`), filter by `stateCodesCsv`, and return JSON array with: `NearbyBranchCode`, `NearbyBranchName`, `BranchCriticality`, `StationKey`, `StationID`, `StationName`, `IdentityResolutionStatus`, `StateCode`, `AlertStatus`, `DistanceToDangerM`, `IsStaleReading`, `ReviewStatus`, `AnalystRiskScore`, `RawSnapshotPath`.

3. **Tool 3: `QueryHeavyRainfallStations`**
   - **Description:** `Returns active Heavy (>= 30 mm/hr) or VeryHeavy (>= 60 mm/hr) rainfall stations with quality and staleness metadata.`
   - **Inputs (Text):** `stateCodesCsv` (optional, default `"ALL"`), `districtKeyword` (optional, default `""`).
   - **Actions:**
     1. `SharePoint` -> **`Get items`** on `Rainfall_Readings_Log`: `IsLatestReading eq 1 and (RainfallSeverity eq 'Heavy' or RainfallSeverity eq 'VeryHeavy')` (**`Top Count = 5000`**).
     2. `Filter array` by `stateCodesCsv` and `districtKeyword`.
     3. Return JSON array with: `StationKey`, `StationID`, `GraphStationKey`, `IdentityResolutionStatus`, `StateCode`, `StationName`, `District`, `Rain1HrMm`, `RainMidnightMm`, `RainfallSeverity`, `DataQualityStatus`, `HasPartialSensorFailure`, `IsStaleReading`, `ReadingAgeMinutes`, `ReadingTimestampISO`, `RawSnapshotPath`.

4. **Tool 4: `CheckPipelineHealth`**
   - **Description:** `Checks State_Config circuit breaker state and today's Pipeline_Audit_Log ingestion metrics to verify data freshness or detect WAF outages.`
   - **Inputs:** None.
   - **Actions:**
     1. Compute `varTodayMYT = @{formatDateTime(convertFromUtc(utcNow(), 'Singapore Standard Time'), 'yyyy-MM-dd')}`.
     2. `SharePoint` -> **`Get items`** on `State_Config` (**`Top Count = 5000`**).
     3. `SharePoint` -> **`Get items`** on `Pipeline_Audit_Log`: `PartitionDate eq '@{variables('varTodayMYT')}'` (**`Top Count = 5000`**).
     4. Return JSON object/array combining: `StateCode`, `CircuitBreakerState`, `CircuitBreakerOpenedAtUtc`, `LastSuccessUtc`, `ExecutionStatus`, `RowsExtracted`, `RowsParsed`, `RowsQuarantined`, `RowsRejectedMalformed`, `OfflineSensorCount`, `PartialSensorFailureCount`, `ThresholdAnomalyCount`, `StaleReadingCount`, `ErrorDetail`.

### Step 4D: Test in Copilot Studio & Publish to Teams
1. Open the built-in **Test your agent** pane on the right side of Copilot Studio.
2. Ask: *"Are there any Warning or Danger flood stations in Johor right now, and is the pipeline healthy?"*
3. Confirm the Activity Map shows Copilot calling `QueryActiveFloodAlerts` and `CheckPipelineHealth`, and that it cites `StationKey`, verbatim `StationID`, and `RawSnapshotPath` without inventing numbers.
4. Click **Channels** -> **Microsoft Teams** -> **Turn on Teams** -> click **Publish** (top-right). Submit for admin app approval if required under `GATE-04`.
