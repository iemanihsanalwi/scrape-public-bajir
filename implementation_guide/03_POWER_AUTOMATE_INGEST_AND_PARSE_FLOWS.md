# Guide 03: Power Automate Solution, Ingest & Parse Flows (`FL1C`, `FL2A`, `FL2B`, `FL1`)

In this guide, you will set up Solution `BCM_FloodTelemetry_Phase1`, create all 7 Connection References and 6 Environment Variables, and build the core ingestion and parsing flows inside `https://make.powerautomate.com`.

> **Watch out (New Designer vs. Classic Designer):**
> Power Automate opens flows in the **New Designer** by default, where several critical settings are hidden or harder to find. Look at the top-right toggle labeled **New designer** and switch it **OFF** (to use **Classic Designer**) whenever you need to configure:
> - **Settings** (`Concurrency Control`, `Retry Policy = None`, `Asynchronous response = Off`, `Timeout`) via the `...` menu on an action
> - **Top Count = 5000** (`Show advanced options` on SharePoint `Get items`)
> - **Configure run after** (when an action runs only on failure or timeout)
> - **Run only users** (on the flow's main Details page, bottom-right panel)
>
> **How to Paste Expressions:** Never paste `@{...}` directly into a plain text box unless the text box is a multi-line body (like JSON or email text). For single-value fields, click the field -> click the **`fx` (Expression)** tab -> paste the formula **without** the outer `@{` and `}` -> click **OK** (or **Add**).

---

## 0. Pre-Step: Create Solution, Connection References & Environment Variables

1. Open `https://make.powerautomate.com` -> confirm your top-right **Environment** is `Prod-BCM-FloodTelemetry` (or your Dev sandbox).
2. Left menu -> **Solutions** -> **+ New solution**:
   - **Display name:** `BCM_FloodTelemetry_Phase1`
   - **Name:** `BCM_FloodTelemetry_Phase1`
   - **Publisher:** Select your organization publisher (or **+ New publisher** named `BCM_Platform`).
   - Click **Create**.

### Create the 7 Connection References
Inside `BCM_FloodTelemetry_Phase1`, click **+ New** -> **More** -> **Connection reference** for each row below:

| Display Name & Name | Connector to Pick | Account to Authenticate Connection |
| :--- | :--- | :--- |
| `CR_SharePoint_RF_Tel` | `SharePoint` | `svc-floodtel-rf` (or your Dev account) |
| `CR_SharePoint_WL_Tel` | `SharePoint` | `svc-floodtel-wl` (or your Dev account) |
| `CR_Excel_RF_Tel` | `Excel Online (Business)` | `svc-floodtel-rf` (or your Dev account) |
| `CR_Excel_WL_Tel` | `Excel Online (Business)` | `svc-floodtel-wl` (or your Dev account) |
| `CR_Teams_Tel` | `Microsoft Teams` | `svc-floodtel-wl` (or Alert Service Account) |
| `CR_Outlook_Tel` | `Office 365 Outlook` | `svc-floodtel-wl` (or Alert Service Account) |
| `CR_HTTP_Tel` | `HTTP` *(Option B only)* | No auth needed (`Authentication = None`); create if Premium/DLP allows |

### Create the 6 Environment Variables
Inside `BCM_FloodTelemetry_Phase1`, click **+ New** -> **More** -> **Environment variable** for each row below (choose **Data Type = Text** for all 6, and enter the value under **Current value**):

| Display Name & Schema Name | Current Value to Enter |
| :--- | :--- |
| `ENV_SiteUrl` | `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` *(no trailing slash)* |
| `ENV_DutyEmailDistro` | Your BCM Duty Officer email distribution list (e.g., `bcm-flood-ops@<bank-domain>.com`) |
| `ENV_PowerAppsPlayUrl` | Leave blank for now (you will fill this in Guide 05 after publishing the Canvas app) |
| `ENV_VerificationFormUrl` | Leave blank for now (you will fill this in Guide 05 after creating the Microsoft Form) |
| `ENV_FormQ1_AlertKeyId` | Leave blank for now (extracted from Microsoft Form pre-filled URL in Guide 05) |
| `ENV_FormQ2_StationId` | Leave blank for now (extracted from Microsoft Form pre-filled URL in Guide 05) |

---

## 1. Flow 1C: `FL1C_DropZone_AutoIngest` (Option C Mandatory Fallback — Build FIRST)

Build this flow first because it uses 100% Standard connectors (zero DLP or Premium HTTP approval required) and gives you an always-on pipeline for Day-1 testing.

> **Watch out (Child Flow Creation Order):** `FL1C` calls `FL2A_Parse_And_Upsert_Rainfall` and `FL2B_Parse_And_Upsert_WaterLevel` at the very end. Because `FL2A` and `FL2B` do not exist yet, build `FL1C` through Step 7 (`Delete file`), save it, build `FL2A` and `FL2B` in Section 2, and then open `FL1C` for 30 seconds to add Step 8 (`Run a Child Flow`).

Inside Solution `BCM_FloodTelemetry_Phase1`, click **+ New** -> **Automation** -> **Cloud flow** -> **Automated**. Name it **`FL1C_DropZone_AutoIngest`**, click **Skip** (or pick SharePoint trigger), and switch **New designer = OFF**.

### Actions Step-by-Step

1. **Trigger:** Search **SharePoint** -> **`When a file is created (properties only)`** *(use `CR_SharePoint_WL_Tel`)*
   - **Site Address:** `ENV_SiteUrl` (from Dynamic content -> Parameters)
   - **Library Name:** `DropZone_Inbound`
2. **Action — Get File Content:**
   - **Connector / Action:** `SharePoint` -> **`Get file content`**
   - **Rename action to:** `Get_DropZone_File_Content`
   - **Site Address:** `ENV_SiteUrl`
   - **File Identifier:** Expression `triggerOutputs()?['body/Identifier']`
3. **Action — Initialize `varIngestRunId`:**
   - **Connector / Action:** `Variable` -> **`Initialize variable`**
   - **Rename action to:** `Init_varIngestRunId`
   - **Name:** `varIngestRunId` | **Type:** `String` | **Value:** Expression `guid()`
4. **Action — Initialize `varCaptureTimestampUtc`:**
   - **Connector / Action:** `Variable` -> **`Initialize variable`**
   - **Rename action to:** `Init_varCaptureTimestampUtc`
   - **Name:** `varCaptureTimestampUtc` | **Type:** `String` | **Value:** Expression `utcNow()`
5. **Action — Initialize `varUtcStamp` & `varPartitionDate`:**
   - Add two **`Initialize variable`** actions (`String`):
     - `varUtcStamp`: Expression `formatDateTime(variables('varCaptureTimestampUtc'), 'yyyyMMddTHHmmssZ')`
     - `varPartitionDate`: Expression `formatDateTime(convertFromUtc(variables('varCaptureTimestampUtc'), 'Singapore Standard Time'), 'yyyy-MM-dd')`
6. **Action — Initialize `varHtml`:**
   - **Connector / Action:** `Variable` -> **`Initialize variable`**
   - **Rename action to:** `Init_varHtml`
   - **Name:** `varHtml` | **Type:** `String` | **Value:** Expression `string(body('Get_DropZone_File_Content'))`
7. **Action — Initialize `varDatasetType` (Auto-Detect WaterLevel vs. Rainfall):**
   - **Connector / Action:** `Variable` -> **`Initialize variable`**
   - **Rename action to:** `Init_varDatasetType`
   - **Name:** `varDatasetType` | **Type:** `String`
   - **Value (Expression tab, remove leading `@`):**
     ```text
     if(or(contains(variables('varHtml'), 'wl-graph'), contains(variables('varHtml'), 'data-th=''wl''')), 'WaterLevel', 'Rainfall')
     ```
8. **Action — Initialize `varStateCode` (`""`):**
   - **Name:** `varStateCode` | **Type:** `String` | **Value:** *(leave blank)*
9. **Action — Step 4a Primary Lookup (`GraphStationKey` in `Stations_Master`):**
   - **Compose** -> rename to `Compose_RawGraphToken`:
     Expression:
     ```text
     if(contains(variables('varHtml'), 'stationid='), trim(first(split(first(split(first(split(last(split(variables('varHtml'), 'stationid=')), '''')), '"')), '&'))), '')
     ```
   - **Compose** -> rename to `Compose_NormalizedGraphKey`:
     Expression (URL-decodes, strips trailing `_`, turns spaces like `SG MUAR` into `SG_MUAR`, uppercases):
     ```text
     if(empty(outputs('Compose_RawGraphToken')), '', toUpper(replace(if(endsWith(decodeUriComponent(outputs('Compose_RawGraphToken')), '_'), substring(decodeUriComponent(outputs('Compose_RawGraphToken')), 0, sub(length(decodeUriComponent(outputs('Compose_RawGraphToken'))), 1)), decodeUriComponent(outputs('Compose_RawGraphToken'))), ' ', '_')))
     ```
   - **Condition** (`Check_HasGraphKey`): `outputs('Compose_NormalizedGraphKey')` **is not equal to** *(empty)*
   - Inside **If yes**:
     - `SharePoint` -> **`Get items`** -> rename to `Get_Station_By_GraphKey`
     - **Site Address:** `ENV_SiteUrl` | **List Name:** `Stations_Master`
     - Click **Show advanced options**:
       - **Filter Query:**
         ```text
         GraphStationKey eq '@{outputs('Compose_NormalizedGraphKey')}' and DatasetType eq '@{variables('varDatasetType')}'
         ```
       - **Top Count:** `5000`
     - **Condition** (`Check_UniqueGraphMatch`): Expression `length(outputs('Get_Station_By_GraphKey')?['body/value'])` **is equal to** `1`
       - Inside **If yes**: `Set variable` (`varStateCode`) = Expression `first(outputs('Get_Station_By_GraphKey')?['body/value'])?['StateCode']`
10. **Action — Step 4b Secondary Lookup (Unique Non-Placeholder `StationID`):**
    - Add **Condition** (`Check_NeedSecondaryLookup`): `variables('varStateCode')` **is equal to** *(leave empty)*
    - Inside **If yes**:
      - **Compose** -> rename to `Compose_FirstStationId`:
        Expression:
        ```text
        if(contains(variables('varHtml'), 'data-th=''Station ID''>'), trim(first(split(last(split(variables('varHtml'), 'data-th=''Station ID''>')), '</td>'))), '')
        ```
      - **Condition** (`Check_ValidStationId`): `and(not(empty(outputs('Compose_FirstStationId'))), not(equals(toLower(outputs('Compose_FirstStationId')), 'no data')))` **is equal to** `true`
      - Inside **If yes**:
        - `SharePoint` -> **`Get items`** -> rename to `Get_Station_By_StationId`
        - **Site Address:** `ENV_SiteUrl` | **List Name:** `Stations_Master`
        - **Filter Query:** `StationID eq '@{outputs('Compose_FirstStationId')}' and DatasetType eq '@{variables('varDatasetType')}'`
        - **Top Count:** `5000`
        - **Condition** (`Check_UniqueStationIdMatch`): Expression `length(outputs('Get_Station_By_StationId')?['body/value'])` **is equal to** `1`
          - Inside **If yes**: `Set variable` (`varStateCode`) = Expression `first(outputs('Get_Station_By_StationId')?['body/value'])?['StateCode']`
11. **Action — Step 4c `<option selected>` Fallback & Quarantine Guard:**
    - Add **Condition** (`Check_NeedOptionFallback`): `variables('varStateCode')` **is equal to** *(empty)*
    - Inside **If yes**:
      - **Compose** -> rename to `Compose_SelectedOptionState`:
        *(Checks if a full Water Level page has `selected` inside a `<select>` option; returns `''` for `searchresultrainfall.php` fragments.)*
        Expression:
        ```text
        if(contains(variables('varHtml'), 'selected>'), take(last(split(first(split(variables('varHtml'), 'selected>')), 'value=''')), 3), '')
        ```
      - **Condition** (`Check_Valid3LetterState`): Expression `contains('PLS,KDH,PNG,PRK,SEL,WLH,PTJ,NSN,MLK,JHR,PHG,TRG,KEL,SRK,SAB,WLP', toUpper(outputs('Compose_SelectedOptionState')))` **is equal to** `true` and `equals(length(outputs('Compose_SelectedOptionState')), 3)`
      - **If yes:** `Set variable` (`varStateCode`) = Expression `toUpper(outputs('Compose_SelectedOptionState'))`
      - **If no (Unresolved HTML — Quarantine & Stop):**
        1. `SharePoint` -> **`Create file`** (`Create_Quarantine_File`):
           - **Folder Path:** `/Raw_Telemetry_Snapshots/Quarantine/@{variables('varPartitionDate')}`
           - **File Name:** `WAF_@{variables('varDatasetType')}_UNKNOWN_@{variables('varUtcStamp')}_@{variables('varIngestRunId')}.html`
           - **File Content:** `variables('varHtml')`
        2. `SharePoint` -> **`Create item`** (`Log_FL1C_Quarantine` on `Pipeline_Audit_Log`):
           - `Title`: `@{variables('varIngestRunId')}_@{variables('varDatasetType')}_UNKNOWN`
           - `IngestRunId`: `@{variables('varIngestRunId')}` | `DatasetType`: `@{variables('varDatasetType')}` | `StateCode`: `UNK` | `PartitionDate`: `@{variables('varPartitionDate')}` | `IngestionOption`: `OptionC_DropZone` | `ExecutionStatus`: `UNEXPECTED_HTML` | `ErrorDetail`: `Could not resolve StateCode from DropZone_Inbound HTML.`
        3. `SharePoint` -> **`Delete file`** (`Delete_Unresolved_DropZone`):
           - **Site Address:** `ENV_SiteUrl` | **File Identifier:** Expression `triggerOutputs()?['body/Identifier']`
        4. `Microsoft Teams` -> **`Post message in a chat or channel`** (`CR_Teams_Tel`) notifying Ops of unresolved `DropZone_Inbound` file.
        5. `Control` -> **`Terminate`** (`Status = Failed`, `Message = StateCode unresolved`).
12. **Action — Archive Verbatim HTML to Immutable `Raw_Telemetry_Snapshots`:**
    - **Connector / Action:** `SharePoint` -> **`Create file`**
    - **Rename action to:** `Archive_Immutable_Snapshot`
    - **Site Address:** `ENV_SiteUrl`
    - **Folder Path:** `/Raw_Telemetry_Snapshots/@{variables('varDatasetType')}/@{variables('varStateCode')}/@{variables('varPartitionDate')}`
    - **File Name:** `@{variables('varDatasetType')}_@{variables('varStateCode')}_@{variables('varUtcStamp')}_@{variables('varIngestRunId')}.html`
    - **File Content:** `variables('varHtml')`
13. **Action — Update Library Metadata Columns:**
    - `SharePoint` -> **`Update file properties`** (`Update_Snapshot_Metadata`)
    - **Library Name:** `Raw_Telemetry_Snapshots` | **Id:** `outputs('Archive_Immutable_Snapshot')?['body/ItemId']`
    - `DatasetType Value`: `variables('varDatasetType')` | `StateCode`: `variables('varStateCode')` | `CaptureDate`: `variables('varPartitionDate')` | `IngestRunId`: `variables('varIngestRunId')` | `ParseStatus Value`: `Pending`
14. **Action — Delete Transient File from `DropZone_Inbound`:**
    - `SharePoint` -> **`Delete file`** (`Delete_Processed_DropZone`)
    - **Site Address:** `ENV_SiteUrl` | **File Identifier:** Expression `triggerOutputs()?['body/Identifier']`
15. **Action — Route to `FL2A` or `FL2B` (Wire this right after Section 2):**
    - Add **Condition** (`Route_By_DatasetType`): `variables('varDatasetType')` **is equal to** `Rainfall`
    - **If yes:** `Flows` -> **`Run a Child Flow`** -> `FL2A_Parse_And_Upsert_Rainfall`
      - Click `...` -> **Settings** -> **Retry Policy:** **`None`**
      - Inputs: `rawHtml` = `variables('varHtml')`, `stateCode` = `variables('varStateCode')`, `ingestRunId` = `variables('varIngestRunId')`, `rawSnapshotPath` = `outputs('Archive_Immutable_Snapshot')?['body/Path']`, `captureTimestampUtc` = `variables('varCaptureTimestampUtc')`, `ingestionOption` = `OptionC_DropZone`
    - **If no:** `Flows` -> **`Run a Child Flow`** -> `FL2B_Parse_And_Upsert_WaterLevel`
      - Click `...` -> **Settings** -> **Retry Policy:** **`None`**
      - Same 6 inputs.

**Save & Flow Checker Checkpoint:** Click **Save** and click **Flow checker** (top-right stethoscope icon). Confirm `0 Errors` and `0 Warnings`.

---

## 2. Flow 2A (`FL2A_Parse_And_Upsert_Rainfall`) & Flow 2B (`FL2B_Parse_And_Upsert_WaterLevel`)

Each dataset gets its own Child Flow bound to its own service account (`svc-floodtel-rf` for `FL2A`, `svc-floodtel-wl` for `FL2B`) with `Concurrency = 1` so Excel Online never hits write-lock collisions.

Below are the exact click-by-click steps for **`FL2B_Parse_And_Upsert_WaterLevel`**. Right after building `FL2B`, use **Save as** (or create a second Instant flow) to create **`FL2A_Parse_And_Upsert_Rainfall`** swapping the 5 Rainfall differences noted in Section 2B.

### 2A. Build `FL2B_Parse_And_Upsert_WaterLevel`

Inside Solution `BCM_FloodTelemetry_Phase1`: **+ New -> Automation -> Cloud flow -> Instant**. Name it **`FL2B_Parse_And_Upsert_WaterLevel`**, pick **Manually trigger a flow**, switch **New designer = OFF**.

1. **Trigger (`Manually trigger a flow`):**
   - Add 6 **Text** inputs: `rawHtml`, `stateCode`, `ingestRunId`, `rawSnapshotPath`, `captureTimestampUtc`, `ingestionOption`.
   - Click `...` on the Trigger -> **Settings**:
     - **Concurrency Control:** **ON** -> **Degree of Parallelism:** **`1`** -> **Done**.
2. **Action — Rate-Limit Guard:**
   - **Connector / Action:** `Schedule` -> **`Delay`** -> rename to `Delay_4s_Before_Script`
   - **Count:** `4` | **Unit:** `Second`
3. **Action — Run Excel Office Script:**
   - **Connector / Action:** `Excel Online (Business)` -> **`Run script from SharePoint library`** *(use `CR_Excel_WL_Tel`)*
   - **Rename action to:** `Run_script_WaterLevel`
   - **SharePoint Site Address:** `ENV_SiteUrl`
   - **Document Library:** `Excel_Staging_Workbooks`
   - **File:** `/FloodTelemetry_WaterLevel_Staging.xlsx`
   - **Script:** `/Scripts/parseWaterLevelHtml.osts` *(appears as `parseWaterLevelHtml`)*
   - **Script Parameters:**
     - `rawHtml`: `triggerBody()?['text']` *(pick `rawHtml` from Dynamic content)*
     - `stateCode`: `triggerBody()?['text_1']` *(pick `stateCode`)*
     - `ingestRunId`: `triggerBody()?['text_2']` *(pick `ingestRunId`)*
     - `rawSnapshotPath`: `triggerBody()?['text_3']` *(pick `rawSnapshotPath`)*
     - `captureTimestampUtc`: `triggerBody()?['text_4']` *(pick `captureTimestampUtc`)*
4. **Action — Parse JSON (Strict Null-Safe Water Level Schema):**
   - **Connector / Action:** `Data Operation` -> **`Parse JSON`**
   - **Rename action to:** `Parse_JSON`
   - **Content:** Expression `body('Run_script_WaterLevel')?['result']`
   - **Schema:** Paste this **exact** JSON schema from `03_OFFICE_SCRIPTS_BLUEPRINT.md`:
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
5. **Action — Script Status Guard:**
   - **Condition** (`Check_Parse_OK`): `body('Parse_JSON')?['status']` **is not equal to** `OK`
   - **If yes:**
     - `SharePoint` -> **`Create item`** (`Log_Parse_Failure` on `Pipeline_Audit_Log`):
       - `Title`: `@{triggerBody()?['ingestRunId']}_WaterLevel_@{triggerBody()?['stateCode']}`
       - `IngestRunId`: `@{triggerBody()?['ingestRunId']}` | `DatasetType`: `WaterLevel` | `StateCode`: `@{triggerBody()?['stateCode']}` | `PartitionDate`: `@{body('Parse_JSON')?['ingestDate']}` | `IngestionOption`: `@{triggerBody()?['ingestionOption']}` | `HttpStatusCode`: `200` | `ExecutionStatus`: `@{if(equals(body('Parse_JSON')?['status'], 'EMPTY_TABLE'), 'SCHEMA_DRIFT', body('Parse_JSON')?['status'])}` | `RowsExtracted`: `0` | `RawSnapshotPath`: `@{triggerBody()?['rawSnapshotPath']}` | `ErrorDetail`: `@{take(body('Parse_JSON')?['diagnosticMessage'], 2000)}`
     - `Control` -> **`Terminate`** (`Status = Failed`, `Message = @{body('Parse_JSON')?['diagnosticMessage']}`)
6. **Action — Reset `State_Config` Circuit Breaker:**
   - `SharePoint` -> **`Get items`** (`Get_StateConfig_Row` on `State_Config`):
     - **Filter Query:** `Title eq '@{triggerBody()?['stateCode']}'` | **Top Count:** `5000`
   - `SharePoint` -> **`Update item`** (`Reset_CircuitBreaker` on `State_Config`):
     - **Id:** Expression `first(outputs('Get_StateConfig_Row')?['body/value'])?['ID']`
     - **Title:** `@{triggerBody()?['stateCode']}`
     - **CircuitBreakerState Value:** `Closed`
     - **ConsecutiveFailures:** `0`
     - **LastSuccessUtc:** `@{triggerBody()?['captureTimestampUtc']}`
7. **Action — Pre-Fetch Active Rows & Stations (`Top Count = 5000`):**
   - `SharePoint` -> **`Get items`** -> rename to `Get_Prior_Active_WL`:
     - **List Name:** `WaterLevel_Readings_Log`
     - **Filter Query:** `StateCode eq '@{triggerBody()?['stateCode']}' and IsLatestReading eq 1`
     - **Top Count:** `5000`
   - `SharePoint` -> **`Get items`** -> rename to `Get_Stations_Master_WL`:
     - **List Name:** `Stations_Master`
     - **Filter Query:** `StateCode eq '@{triggerBody()?['stateCode']}' and DatasetType eq 'WaterLevel'`
     - **Top Count:** `5000`
8. **Action — Build 80-Op SharePoint REST `_api/$batch` Operations Array (`StationKey` Matching Only):**
   - Initialize variables:
     - `varOpsArray` (`Array`, value `[]`)
     - `varSitePath` (`String`, Expression `concat('/sites/', last(split(parameters('ENV_SiteUrl'), '/sites/')))`)
     - `varCRLF` (`String`, Expression `uriComponentToString('%0D%0A')`)
     - `varBatchErrors` (`Integer`, value `0`)
   - Add **`Condition`** (`Check_Has_NewRows`): Expression `greater(length(body('Parse_JSON')?['newRows']), 0)` **is equal to** `true`.
   - Inside **If yes**, add **`Apply to each`** (`For_Each_NewRow`) over `body('Parse_JSON')?['newRows']`:
     - **Action A — Find Matching Prior Active Row by `StationKey` (NEVER `StationID`):**
       - `Data Operation` -> **`Filter array`** (`Filter_Prior_By_StationKey`)
       - **From:** `outputs('Get_Prior_Active_WL')?['body/value']`
       - **Condition (Edit in advanced mode):**
         ```text
         @and(equals(item()?['StationKey'], items('For_Each_NewRow')?['stationKey']), not(equals(item()?['Title'], items('For_Each_NewRow')?['compositeKey'])))
         ```
       - Add **`Apply to each`** (`For_Each_Prior_Deactivate`) over `body('Filter_Prior_By_StationKey')`:
         - `Variable` -> **`Append to array variable`** (`varOpsArray`):
           ```text
           @{concat('Content-Type: application/http', variables('varCRLF'), 'Content-Transfer-Encoding: binary', variables('varCRLF'), variables('varCRLF'), 'MERGE ', variables('varSitePath'), '/_api/web/lists/getbytitle(''WaterLevel_Readings_Log'')/items(', string(items('For_Each_Prior_Deactivate')?['ID']), ') HTTP/1.1', variables('varCRLF'), 'If-Match: *', variables('varCRLF'), 'Content-Type: application/json;odata=nometadata', variables('varCRLF'), 'Accept: application/json;odata=nometadata', variables('varCRLF'), variables('varCRLF'), '{"IsLatestReading":0}')}
           ```
     - **Action B — Insert New Log Row (`IsLatestReading = 1`):**
       - `Compose` (`Compose_ReadingUtc`):
         Expression: `convertToUtc(substring(items('For_Each_NewRow')?['readingTimestampIso'], 0, 19), 'Singapore Standard Time', 'yyyy-MM-ddTHH:mm:ssZ')`
       - `Compose` (`Compose_LogJson`):
         Expression:
         ```text
         string(json(concat('{"Title":"', items('For_Each_NewRow')?['compositeKey'], '","StationKey":"', items('For_Each_NewRow')?['stationKey'], '","StationID":"', items('For_Each_NewRow')?['stationId'], '","GraphStationKey":"', items('For_Each_NewRow')?['graphStationKey'], '","SourceGraphIdRaw":"', items('For_Each_NewRow')?['graphStationKeyRaw'], '","IdentityResolutionStatus":"', items('For_Each_NewRow')?['identityResolutionStatus'], '","StateCode":"', items('For_Each_NewRow')?['stateCode'], '","StationName":"', replace(items('For_Each_NewRow')?['stationName'], '"', '\"'), '","District":"', replace(items('For_Each_NewRow')?['district'], '"', '\"'), '","MainBasin":"', replace(items('For_Each_NewRow')?['mainBasin'], '"', '\"'), '","SubBasin":"', replace(items('For_Each_NewRow')?['subBasin'], '"', '\"'), '","ReadingTimestampISO":"', items('For_Each_NewRow')?['readingTimestampIso'], '","ReadingTimestampUTC":"', outputs('Compose_ReadingUtc'), '","PartitionDate":"', items('For_Each_NewRow')?['partitionDate'], '","StatePartitionKey":"', items('For_Each_NewRow')?['stateCode'], '_', items('For_Each_NewRow')?['partitionDate'], '","PruneBucketKey":"', items('For_Each_NewRow')?['pruneBucketKey'], '","WaterLevelM":', if(equals(items('For_Each_NewRow')?['waterLevelM'], null), 'null', string(items('For_Each_NewRow')?['waterLevelM'])), ',"NormalM":', if(equals(items('For_Each_NewRow')?['normalM'], null), 'null', string(items('For_Each_NewRow')?['normalM'])), ',"AlertM":', if(equals(items('For_Each_NewRow')?['alertM'], null), 'null', string(items('For_Each_NewRow')?['alertM'])), ',"WarningM":', if(equals(items('For_Each_NewRow')?['warningM'], null), 'null', string(items('For_Each_NewRow')?['warningM'])), ',"DangerM":', if(equals(items('For_Each_NewRow')?['dangerM'], null), 'null', string(items('For_Each_NewRow')?['dangerM'])), ',"AlertStatus":"', items('For_Each_NewRow')?['alertStatus'], '","DistanceToDangerM":', if(equals(items('For_Each_NewRow')?['distanceToDangerM'], null), 'null', string(items('For_Each_NewRow')?['distanceToDangerM'])), ',"SourceCssStatusId":"', items('For_Each_NewRow')?['sourceCssStatusId'], '","ThresholdAnomalyFlag":', string(items('For_Each_NewRow')?['thresholdAnomalyFlag']), ',"ThresholdAnomalyType":"', items('For_Each_NewRow')?['thresholdAnomalyType'], '","ThresholdValidationStatus":"', items('For_Each_NewRow')?['thresholdValidationStatus'], '","IsOfflineSensor":', string(items('For_Each_NewRow')?['isOfflineSensor']), ',"IsStaleReading":', string(items('For_Each_NewRow')?['isStaleReading']), ',"ReadingAgeMinutes":', string(items('For_Each_NewRow')?['readingAgeMinutes']), ',"IsLatestReading":1,"IngestRunId":"', items('For_Each_NewRow')?['ingestRunId'], '","RawSnapshotPath":"', items('For_Each_NewRow')?['rawSnapshotPath'], '"}')))
         ```
       - `Variable` -> **`Append to array variable`** (`varOpsArray`):
         ```text
         @{concat('Content-Type: application/http', variables('varCRLF'), 'Content-Transfer-Encoding: binary', variables('varCRLF'), variables('varCRLF'), 'POST ', variables('varSitePath'), '/_api/web/lists/getbytitle(''WaterLevel_Readings_Log'')/items HTTP/1.1', variables('varCRLF'), 'Content-Type: application/json;odata=nometadata', variables('varCRLF'), 'Accept: application/json;odata=nometadata', variables('varCRLF'), variables('varCRLF'), outputs('Compose_LogJson'))}
         ```
     - **Action C — Upsert `Stations_Master` by `StationKey` (`Title`):**
       - `Data Operation` -> **`Filter array`** (`Filter_Master_By_StationKey`) over `outputs('Get_Stations_Master_WL')?['body/value']` where `@equals(item()?['Title'], items('For_Each_NewRow')?['stationKey'])`.
       - `Compose` (`Compose_MasterJson`):
         ```text
         @{concat('{"Title":"', items('For_Each_NewRow')?['stationKey'], '","StationID":"', items('For_Each_NewRow')?['stationId'], '","DatasetType":"WaterLevel","GraphStationKey":"', items('For_Each_NewRow')?['graphStationKey'], '","GraphStationKeyRaw":"', items('For_Each_NewRow')?['graphStationKeyRaw'], '","CoLocatedSiteKey":"', if(empty(items('For_Each_NewRow')?['graphStationKey']), '', concat(items('For_Each_NewRow')?['stateCode'], '|', items('For_Each_NewRow')?['graphStationKey'])), '","IdentityResolutionStatus":"', items('For_Each_NewRow')?['identityResolutionStatus'], '","StateCode":"', items('For_Each_NewRow')?['stateCode'], '","StationName":"', replace(items('For_Each_NewRow')?['stationName'], '"', '\"'), '","District":"', replace(items('For_Each_NewRow')?['district'], '"', '\"'), '","MainBasin":"', replace(items('For_Each_NewRow')?['mainBasin'], '"', '\"'), '","SubBasin":"', replace(items('For_Each_NewRow')?['subBasin'], '"', '\"'), '","NormalLevelM":', if(equals(items('For_Each_NewRow')?['normalM'], null), 'null', string(items('For_Each_NewRow')?['normalM'])), ',"AlertLevelM":', if(equals(items('For_Each_NewRow')?['alertM'], null), 'null', string(items('For_Each_NewRow')?['alertM'])), ',"WarningLevelM":', if(equals(items('For_Each_NewRow')?['warningM'], null), 'null', string(items('For_Each_NewRow')?['warningM'])), ',"DangerLevelM":', if(equals(items('For_Each_NewRow')?['dangerM'], null), 'null', string(items('For_Each_NewRow')?['dangerM'])), ',"ThresholdAnomalyFlag":', string(items('For_Each_NewRow')?['thresholdAnomalyFlag']), ',"ThresholdAnomalyType":"', items('For_Each_NewRow')?['thresholdAnomalyType'], '","LastReadingTimestampISO":"', items('For_Each_NewRow')?['readingTimestampIso'], '","IsActiveSensor":', string(not(items('For_Each_NewRow')?['isOfflineSensor'])), '}')}
         ```
       - `Variable` -> **`Append to array variable`** (`varOpsArray`):
         ```text
         @{if(greater(length(body('Filter_Master_By_StationKey')), 0), concat('Content-Type: application/http', variables('varCRLF'), 'Content-Transfer-Encoding: binary', variables('varCRLF'), variables('varCRLF'), 'MERGE ', variables('varSitePath'), '/_api/web/lists/getbytitle(''Stations_Master'')/items(', string(first(body('Filter_Master_By_StationKey'))?['ID']), ') HTTP/1.1', variables('varCRLF'), 'If-Match: *', variables('varCRLF'), 'Content-Type: application/json;odata=nometadata', variables('varCRLF'), 'Accept: application/json;odata=nometadata', variables('varCRLF'), variables('varCRLF'), outputs('Compose_MasterJson')), concat('Content-Type: application/http', variables('varCRLF'), 'Content-Transfer-Encoding: binary', variables('varCRLF'), variables('varCRLF'), 'POST ', variables('varSitePath'), '/_api/web/lists/getbytitle(''Stations_Master'')/items HTTP/1.1', variables('varCRLF'), 'Content-Type: application/json;odata=nometadata', variables('varCRLF'), 'Accept: application/json;odata=nometadata', variables('varCRLF'), variables('varCRLF'), outputs('Compose_MasterJson')))}
         ```
   - **Action D — Chunk `varOpsArray` into 80-Op `_api/$batch` Calls:**
     - Inside **If yes** (right after `For_Each_NewRow`), add **`Apply to each`** (`For_Each_80Op_Batch`):
       - **Select an output from previous steps:** Expression `range(0, div(add(length(variables('varOpsArray')), 79), 80))`
       - `Compose` (`Compose_BatchBoundary`): Expression `concat('batch_', guid())`
       - `Compose` (`Compose_ChangesetBoundary`): Expression `concat('changeset_', guid())`
       - `Compose` (`Compose_ChunkOps`): Expression `take(skip(variables('varOpsArray'), mul(items('For_Each_80Op_Batch'), 80)), 80)`
       - `Compose` (`Compose_BatchBody`):
         ```text
         @{concat('--', outputs('Compose_BatchBoundary'), variables('varCRLF'), 'Content-Type: multipart/mixed; boundary="', outputs('Compose_ChangesetBoundary'), '"', variables('varCRLF'), variables('varCRLF'), '--', outputs('Compose_ChangesetBoundary'), variables('varCRLF'), join(outputs('Compose_ChunkOps'), concat(variables('varCRLF'), '--', outputs('Compose_ChangesetBoundary'), variables('varCRLF'))), variables('varCRLF'), '--', outputs('Compose_ChangesetBoundary'), '--', variables('varCRLF'), '--', outputs('Compose_BatchBoundary'), '--')}
         ```
       - `SharePoint` -> **`Send an HTTP request to SharePoint`** -> rename to `Send_HTTP_Batch`:
         - **Site Address:** `ENV_SiteUrl`
         - **Method:** `POST`
         - **Uri:** `_api/$batch`
         - **Headers:** Key `Content-Type` | Value `multipart/mixed; boundary="@{outputs('Compose_BatchBoundary')}"`
         - **Body:** `outputs('Compose_BatchBody')`
       - **Non-Transactional Changeset Response Guard:** Add **`Condition`** (`Check_Batch_Partial_Errors`):
         Expression:
         ```text
         or(contains(string(body('Send_HTTP_Batch')), 'HTTP/1.1 4'), contains(string(body('Send_HTTP_Batch')), 'HTTP/1.1 5'))
         ```
         - Inside **If yes:** `Increment variable` (`varBatchErrors` by `1`) + `Compose` (`Compose_BatchErrorSnippet` = `@{take(string(body('Send_HTTP_Batch')), 1800)}`).
9. **Action — Create `Pipeline_Audit_Log` Item:**
   - `SharePoint` -> **`Create item`** (`Create_Audit_Log_WL` on `Pipeline_Audit_Log`):
     - `Title`: `@{triggerBody()?['ingestRunId']}_WaterLevel_@{triggerBody()?['stateCode']}`
     - `IngestRunId`: `@{triggerBody()?['ingestRunId']}`
     - `DatasetType Value`: `WaterLevel`
     - `StateCode`: `@{triggerBody()?['stateCode']}`
     - `PartitionDate`: `@{body('Parse_JSON')?['ingestDate']}`
     - `IngestionOption Value`: `@{triggerBody()?['ingestionOption']}`
     - `HttpStatusCode`: `200`
     - `ExecutionStatus Value` (Expression tab):
       ```text
       if(or(greater(variables('varBatchErrors'), 0), or(greater(body('Parse_JSON')?['rowsQuarantined'], 0), greater(body('Parse_JSON')?['rowsRejectedMalformed'], 0))), 'OK_WITH_WARNINGS', 'OK')
       ```
     - `RowsExtracted`: `body('Parse_JSON')?['rowsExtracted']`
     - `RowsParsed`: `body('Parse_JSON')?['rowsParsed']`
     - `RowsInserted`: `body('Parse_JSON')?['rowsInserted']`
     - `RowsDeduplicated`: `body('Parse_JSON')?['rowsDeduplicated']`
     - `RowsQuarantined`: `body('Parse_JSON')?['rowsQuarantined']`
     - `RowsRejectedMalformed`: `body('Parse_JSON')?['rowsRejectedMalformed']`
     - `OfflineSensorCount`: `body('Parse_JSON')?['offlineSensorCount']`
     - `PartialSensorFailureCount`: `0`
     - `ThresholdAnomalyCount`: `body('Parse_JSON')?['thresholdAnomalyCount']`
     - `StaleReadingCount`: `body('Parse_JSON')?['staleReadingCount']`
     - `IdentityCollisionCount`: `body('Parse_JSON')?['identityCollisionCount']`
     - `MissingSourceIdCount`: `body('Parse_JSON')?['missingSourceIdCount']`
     - `AlertTriggerCount`: Expression `length(body('Parse_JSON')?['breachedStations'])`
     - `RawSnapshotPath`: `@{triggerBody()?['rawSnapshotPath']}`
     - `RejectionSummary`: Expression `take(concat('Quarantined:', string(body('Parse_JSON')?['quarantinedRows']), '|Rejected:', string(body('Parse_JSON')?['rejectedRows'])), 2000)`
10. **Action — Non-Blocking Alert Hand-Off (`FL3`):**
    *(Wire this action right after building `FL3` in Guide 04.)*
    - **Condition** (`Check_Has_Breaches`): Expression `greater(length(body('Parse_JSON')?['breachedStations']), 0)` **is equal to** `true`.
    - Inside **If yes:** `Flows` -> **`Run a Child Flow`** -> `FL3_Flood_Threshold_Alerting`
      - `...` -> **Settings** -> **Retry Policy:** **`None`**
      - Inputs: `alertsJson` = `@{string(body('Parse_JSON')?['breachedStations'])}`, `datasetType` = `WaterLevel`, `stateCode` = `@{triggerBody()?['stateCode']}`, `ingestRunId` = `@{triggerBody()?['ingestRunId']}`, `rawSnapshotPath` = `@{triggerBody()?['rawSnapshotPath']}`
11. **Action — Respond to Parent Flow:**
    - `Power Apps` -> **`Respond to a PowerApp or flow`** -> add Text output `status` = `@{body('Parse_JSON')?['status']}`.
12. **CRITICAL — Set `Run only users`:**
    - Save `FL2B_Parse_And_Upsert_WaterLevel` -> click the back arrow `<-` to open its Flow Details page.
    - In the bottom-right **Run only users** box, click **Edit**.
    - Change every connector from **Provided by run-only user** to:
      - `SharePoint` -> **`Use this connection (CR_SharePoint_WL_Tel)`**
      - `Excel Online (Business)` -> **`Use this connection (CR_Excel_WL_Tel)`**
    - Click **Save**.

### 2B. Build `FL2A_Parse_And_Upsert_Rainfall` (Mirrors `FL2B`)

Create **`FL2A_Parse_And_Upsert_Rainfall`** with the exact same structure as `FL2B`, changing only these 6 items:
1. **Connections & `Run only users`:** Bind to **`CR_Excel_RF_Tel`** and **`CR_SharePoint_RF_Tel`**.
2. **`Run script`:** File = `/FloodTelemetry_Rainfall_Staging.xlsx`, Script = `parseRainfallHtml.osts` (`Run_script_Rainfall`).
3. **`Parse JSON` Schema:** Paste the **Rainfall Result Schema** verbatim from `m365-automation-plan/03_OFFICE_SCRIPTS_BLUEPRINT.md` Section 5 (which uses `dailyDatesIso`, `rainT6Mm..rainT1Mm`, `rainMidnightMm`, `rain1HrMm`, `rainfallSeverity`, `dataQualityStatus`, `hasPartialSensorFailure`, `historicalValidDaysCount`, `severeAlertCount`, `severeRainfallAlerts`).
4. **Target Lists & Filter:** `Rainfall_Readings_Log` (`StateCode eq '...' and IsLatestReading eq 1`) and `Stations_Master` (`StateCode eq '...' and DatasetType eq 'Rainfall'`).
5. **`$batch` JSON Fields:** For `Rainfall_Readings_Log`, write `DailyDatesCsv`, `RainT6Mm..RainT1Mm`, `RainMidnightMm`, `Rain1HrMm`, `RainfallSeverity`, `DataQualityStatus`, `HasPartialSensorFailure`, `HistoricalValidDaysCount` (and omit WaterLevel threshold columns). For `Stations_Master`, set `DatasetType = "Rainfall"`, `MainBasin = "N/A"`, `SubBasin = "N/A"`, `ThresholdAnomalyFlag = false`, `ThresholdAnomalyType = "None"`.
6. **Audit & `FL3` Handoff:** `PartialSensorFailureCount = body('Parse_JSON')?['partialSensorFailureCount']`, `ThresholdAnomalyCount = 0`, `AlertTriggerCount = length(body('Parse_JSON')?['severeRainfallAlerts'])`, and pass `alertsJson = @{string(body('Parse_JSON')?['severeRainfallAlerts'])}` and `datasetType = Rainfall` to `FL3`.

*(Now return to `FL1C_DropZone_AutoIngest` Step 15 and wire `FL2A` and `FL2B` into the `Run a Child Flow` actions, both with `Retry Policy = None`!)*

---

## 3. Flow 1: `FL1_FloodTelemetry_Ingest_And_Archive` (Option B Primary)

> **Watch out (Static-URI Switch Rule for Banking DLP):**
> Do NOT put a dynamic URL expression like `concat('https://...', StateCode)` inside the `HTTP` action's **URI** box. Power Platform DLP Endpoint Filtering only inspects literal static strings typed directly into each `HTTP` action. If you use a dynamic expression, DLP will block the flow at save time!

Inside Solution `BCM_FloodTelemetry_Phase1`: **+ New -> Automation -> Cloud flow -> Scheduled**. Name it **`FL1_FloodTelemetry_Ingest_And_Archive`**, set **Interval = `60` `Minute`** (`30` during monsoon surge), click **Create**, and turn **New designer = OFF**.

1. **Trigger (`Recurrence`):** Click **Edit -> Show advanced options** -> **Time zone:** `(UTC+08:00) Kuala Lumpur, Singapore`.
2. **Initialize 4 Variables:**
   - `varIngestRunId` (`String`): Expression `guid()`
   - `varCaptureTimestampUtc` (`String`): Expression `utcNow()`
   - `varUtcStamp` (`String`): Expression `formatDateTime(variables('varCaptureTimestampUtc'), 'yyyyMMddTHHmmssZ')`
   - `varPartitionDate` (`String`): Expression `formatDateTime(convertFromUtc(variables('varCaptureTimestampUtc'), 'Singapore Standard Time'), 'yyyy-MM-dd')`
3. **Action — Get Enabled States (`State_Config`):**
   - `SharePoint` -> **`Get items`** (`Get_Enabled_States` on `State_Config`, `CR_SharePoint_WL_Tel`)
   - **Filter Query:**
     ```text
     IsEnabled eq 1 and (CircuitBreakerState ne 'Open' or CircuitBreakerOpenedAtUtc lt '@{addHours(utcNow(), -2)}')
     ```
   - **Top Count:** `5000`
4. **Action — `Apply to each` (`Apply_to_each`) over `outputs('Get_Enabled_States')?['body/value']`:**
   - Click `...` -> **Settings** -> **Concurrency Control = ON**, **Degree of Parallelism = `1`** -> **Done**.
   - Inside `Apply_to_each`, add `Control` -> **`Switch`** (`Switch_StateCode`):
     - **On:** Expression `items('Apply_to_each')?['Title']`
   - **Case `JHR` (Build this case first; duplicate for the other 15 states using the same pattern):**
     1. **Action — `HTTP` (`HTTP_WaterLevel_JHR`):**
        - **Method:** `GET`
        - **URI (static literal):** `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=JHR&district=ALL&station=ALL`
        - **Headers:** Click the **`T` (Switch to text mode)** icon in the Headers box and paste this exact JSON:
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
        - **Show advanced options -> Cookie:** Leave blank *(never replay cookies across Azure SNAT IPs)*. **Authentication:** `None`.
        - Click `...` -> **Settings** -> **Retry Policy:** **`None`** (we handle retries in `FL4` with jitter).
     2. **Action — Pre-Parse Telemetry Validation Gate (WaterLevel):**
        - Add **`Condition`** (`Gate_WaterLevel_JHR`) -> click **Edit in advanced mode** and paste:
          ```text
          @and(equals(outputs('HTTP_WaterLevel_JHR')?['statusCode'], 200), contains(string(outputs('HTTP_WaterLevel_JHR')?['body']), 'normaltable1'), contains(string(outputs('HTTP_WaterLevel_JHR')?['body']), 'class=''item'''))
          ```
        - Click `...` -> **Configure run after** -> check **is successful**, **has failed**, AND **has timed out** -> **Done**.
        - **If yes:**
          - `SharePoint` -> **`Create file`** (`Archive_WL_JHR`) in `/Raw_Telemetry_Snapshots/WaterLevel/JHR/@{variables('varPartitionDate')}` named `WaterLevel_JHR_@{variables('varUtcStamp')}_@{variables('varIngestRunId')}.html` with content `body('HTTP_WaterLevel_JHR')`.
          - `Flows` -> **`Run a Child Flow`** -> `FL2B_Parse_And_Upsert_WaterLevel` (`Retry Policy = None`, `ingestionOption = OptionB_HTTP`).
        - **If no:**
          - `Flows` -> **`Run a Child Flow`** -> `FL4_WAF_Retry_And_DeadLetter` (`Retry Policy = None` — wired after Guide 04).
     3. **Action — Jitter Delay:**
        - `Schedule` -> **`Delay`** -> **Count:** Expression `rand(4, 9)` | **Unit:** `Second`
     4. **Action — `HTTP` (`HTTP_Rainfall_JHR`):**
        - **Method:** `GET`
        - **URI (static literal):** `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0`
        - **Headers:** Same navigation headers as above, changing `"Referer"` to:
          `"https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=JHR&type=NEGERI"`
        - **Authentication:** `None` | **Settings -> Retry Policy:** `None`.
     5. **Action — Pre-Parse Telemetry Validation Gate (Rainfall):**
        - Add **`Condition`** (`Gate_Rainfall_JHR`) -> **Edit in advanced mode**:
          ```text
          @and(equals(outputs('HTTP_Rainfall_JHR')?['statusCode'], 200), contains(string(outputs('HTTP_Rainfall_JHR')?['body']), 'normaltable1'), contains(string(outputs('HTTP_Rainfall_JHR')?['body']), 'data-th=''No'''))
          ```
        - **Configure run after:** check **is successful**, **has failed**, AND **has timed out**.
        - **If yes:**
          - `SharePoint` -> **`Create file`** (`Archive_RF_JHR`) in `/Raw_Telemetry_Snapshots/Rainfall/JHR/@{variables('varPartitionDate')}` named `Rainfall_JHR_@{variables('varUtcStamp')}_@{variables('varIngestRunId')}.html` with content `body('HTTP_Rainfall_JHR')`.
          - `Flows` -> **`Run a Child Flow`** -> `FL2A_Parse_And_Upsert_Rainfall` (`Retry Policy = None`, `ingestionOption = OptionB_HTTP`).
        - **If no:**
          - `Flows` -> **`Run a Child Flow`** -> `FL4_WAF_Retry_And_DeadLetter` (`Retry Policy = None`).
   - *(Tip: Use **Copy to my clipboard (Preview)** on a `Scope` wrapping steps 1–5 inside `Case JHR`, paste into the other 15 `Switch` cases `PLS`, `KDH`, `PNG`, `PRK`, `SEL`, `WLH`, `PTJ`, `NSN`, `MLK`, `PHG`, `TRG`, `KEL`, `SRK`, `SAB`, `WLP`, and replace `JHR` in each static URI and Referer before Wave 2/3 rollout.)*

**Save & Flow Checker Checkpoint:** Click **Save** and **Flow checker**. Note that if Option B (`HTTP`) is still waiting on `GATE-01`/`GATE-02`, keep `FL1` turned **OFF** and run everything cleanly via `FL1C_DropZone_AutoIngest` until IT approves `GATE-02`.
