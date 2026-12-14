# Guide 07: 1-State (`JHR`) End-to-End Smoke Test & Troubleshooting

In this guide, you will test the entire pipeline end-to-end for **Johor (`JHR`)** first—using Option C (`DropZone_Inbound`) and Option B (`FL1`, if approved)—before turning on `FL5` or enabling the remaining 15 states.

> **Watch out:** Keep `FL5_Daily_Rolling_Archive_And_Prune` **Turned OFF** during Steps 1–6 so you can inspect every test row calmly. Only turn `FL5` **ON** in Step 7 after every check passes!

---

## 1. Option C Smoke Test (`DropZone_Inbound` — Works Day 1 With Zero DLP Changes)

### Step 1A: Save & Upload Johor (`JHR`) Water Level HTML First
*(Upload Water Level first or seed `Stations_Master` with `JHR` first; wait ~30 seconds before uploading Rainfall so `FL1C` finishes cleanly.)*
1. In your corporate browser, open:
   `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=JHR&district=ALL&station=ALL`
2. Press **`Ctrl+S`**, change **Save as type** to **Webpage, HTML Only** (`.html`), and save as `jhr-wl-test.html`.
3. Also open the Rainfall endpoint in another browser tab:
   `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0`
   Press **`Ctrl+S`** -> **Webpage, HTML Only** -> save as `jhr-rf-test.html`.
   > **Watch out:** Because `searchresultrainfall.php` returns an HTML fragment without a `<select>` dropdown, `FL1C` resolves `StateCode` by looking up `GraphStationKey` (or unique `StationID`) in `Stations_Master`. Before dropping `jhr-rf-test.html` on a brand-new empty site, make sure either:
   > - One `Stations_Master` row for `JHR` Rainfall already exists (e.g., `RF|JHR|G:27251`, `StationID = 0200012`, `GraphStationKey = 27251`, `DatasetType = Rainfall`, `StateCode = JHR`), **OR**
   > - You ran `FL1` once for `JHR` (Option B), which auto-populates `Stations_Master` for all 220 `JHR` Rainfall stations.
4. Open `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` -> **`DropZone_Inbound`** -> click **Upload -> Files** -> upload `jhr-wl-test.html`. Wait 30 seconds, then upload `jhr-rf-test.html`.

---

## 2. Option B Smoke Test (`FL1` Manual Run for `JHR` — When `GATE-01`/`GATE-02` Approved)

1. Confirm in `State_Config` that **ONLY `JHR`** has `IsEnabled = Yes` and `CircuitBreakerState = Closed`.
2. Open `https://make.powerautomate.com` -> Solution `BCM_FloodTelemetry_Phase1` -> open **`FL1_FloodTelemetry_Ingest_And_Archive`**.
3. Turn `FL1` **ON**, then click **Run -> Run flow** (top bar) to trigger an immediate manual run without waiting 60 minutes.
4. Click into the active run in **28-day run history** and wait for green checkmarks across `Case JHR` (`HTTP_WaterLevel_JHR`, `Delay`, `HTTP_Rainfall_JHR`, `FL2B`, `FL2A`).

---

## 3. Step-by-Step Verification Checklist (After Option C or Option B Run)

Check each item directly in your browser:

1. **Raw Evidence & Drop-Zone Cleanup:**
   - [ ] Open `DropZone_Inbound` -> confirm it is **empty** (`jhr-wl-test.html` and `jhr-rf-test.html` were deleted by `FL1C`).
   - [ ] Open `Raw_Telemetry_Snapshots/WaterLevel/JHR/{YYYY-MM-DD}/` and `Raw_Telemetry_Snapshots/Rainfall/JHR/{YYYY-MM-DD}/` -> confirm both byte-exact `.html` files exist and have `DatasetType`, `StateCode = JHR`, and `IngestRunId` populated.
2. **Excel Online Staging Checks:**
   - [ ] Open `Excel_Staging_Workbooks/FloodTelemetry_WaterLevel_Staging.xlsx` (read-only view is fine; close tab afterward):
     - Confirm ~97 rows were appended to `tblWaterLevelReadings`.
     - Confirm `0200012` retains its leading zero (`StationID` is `0200012`, not `200012`).
   - [ ] Open `Excel_Staging_Workbooks/FloodTelemetry_Rainfall_Staging.xlsx`:
     - Confirm ~220 rows were appended to `tblRainfallReadings`.
     - Filter `StationID` to `1832001`: confirm **2 separate rows** exist (`RF|JHR|G:1932001` Felda Air Hitam AND `RF|JHR|G:1832001` Empangan Machap).
     - Filter `StationID` to `2027001`: confirm **2 separate rows** exist (`RF|JHR|G:25905` Air Hitam Bt. 15 AND `RF|JHR|G:SG_MUAR` Telok Rimba).
     - Filter `StationID` to `2430002`: confirm `IsOfflineSensor = FALSE` and `HasPartialSensorFailure = TRUE` (partial `-9999.0` history does not mark a valid current reading offline).
3. **SharePoint Lists & 100% Row-Accounting Invariant:**
   - [ ] Open **`WaterLevel_Readings_Log`** and **`Rainfall_Readings_Log`**: confirm `IsLatestReading = 1` rows match Excel counts and `ReadingTimestampUTC` is populated.
   - [ ] Open **`Stations_Master`**: confirm `JHR` Rainfall and Water Level stations were upserted keyed on `Title` (`CanonicalStationKey`).
   - [ ] Open **`Pipeline_Audit_Log`**: open the latest `JHR` Rainfall and Water Level rows and verify:
     - `ExecutionStatus` is `OK` (or `OK_WITH_WARNINGS` if any row was quarantined).
     - **`RowsExtracted === RowsParsed + RowsQuarantined + RowsRejectedMalformed`**.
     - **`RowsParsed === RowsInserted + RowsDeduplicated`**.
4. **Idempotency Re-Run Test:**
   - [ ] Drop the exact same `jhr-wl-test.html` into `DropZone_Inbound` a second time (or re-run `FL1` within the same 15-minute window before station timestamps advance).
   - [ ] Open the new row in `Pipeline_Audit_Log`: verify **`RowsInserted = 0`** and **`RowsDeduplicated = RowsParsed`**.
   - [ ] Open `WaterLevel_Readings_Log`: verify the prior `IsLatestReading = 1` rows were **NOT** overwritten or deactivated to `0`.
5. **Teams Adaptive Card, Power Apps & Pre-Filled Form Test:**
   - [ ] If live `JHR` had any `Warning`/`Danger` or `Heavy`/`VeryHeavy` station, open your BCM Incident Channel in **Microsoft Teams** and inspect the Adaptive Card. *(If `JHR` currently has zero floods, run `FL3_Flood_Threshold_Alerting` manually in `make.powerautomate.com` -> **Test -> Manually** with a 1-item synthetic `Warning` JSON array for `WL|JHR|G:27251` to verify the card.)*
   - [ ] Click **One-Click Verify (Power Apps)** on the Teams card -> confirm `BCM_Alert_Verification_Workbench` opens directly to that `StationKey` with zero typing -> submit Score `2` -> verify `Alert_Review_Queue` updates.
   - [ ] Click **Submit Risk Score (Pre-Filled Form)** -> confirm Questions 1 and 2 arrive pre-filled -> submit -> verify `FL_Forms_Alert_Verification` updates `Alert_Review_Queue` and posts a Teams confirmation.
6. **Copilot Studio Test:**
   - [ ] Open `https://copilotstudio.microsoft.com` -> `BCM Flood Risk Advisor` -> **Test** pane -> ask: *"Check Johor flood status and pipeline health."* Confirm it returns real `Pipeline_Audit_Log` / `WaterLevel_Readings_Log` data citing `StationKey`, verbatim `StationID`, and `RawSnapshotPath`.
7. **Turn ON `FL5` & Roll Out Waves 1–3:**
   - [ ] Open `FL5_Daily_Rolling_Archive_And_Prune` in `make.powerautomate.com` and click **Turn on**.
   - [ ] **Wave 1 (`JHR`, `PHG`, `TRG`, `KEL`):** Enable `PHG`, `TRG`, `KEL` in `State_Config` (`IsEnabled = Yes`) and run a 48-hour soak test (`>= 99%` `OK` parse rate, 0 silent collisions) -> obtain CAB **`GATE-05`** sign-off.
   - [ ] **Wave 2 (`SEL`, `WLH`, `PTJ`, `NSN`, `MLK`, `PRK`):** Enable in `State_Config` after duplicating the static-URI `Switch` cases in `FL1`/`FL4`. Verify full cycle `< 12 min` and SharePoint `429` `< 1%`.
   - [ ] **Wave 3 (`PLS`, `KDH`, `PNG`, `SRK`, `SAB`, `WLP`):** Enable final 6 states; verify `SRK` Column-0 Excel read stays `< 2.5 MB` and `PruneBucketKey` stays `<= 2,400` rows/query.

---

## 4. Beginner Troubleshooting Cheat Sheet (Browser-Only Fixes)

| Error Symptom | Exact Cause | Browser-Only Fix |
| :--- | :--- | :--- |
| **SharePoint `Column 'XYZ' does not exist` in `Get items` or `$batch`** | Column was created with a space in its name (e.g., `Station Key`), giving it a permanent `_x0020_` internal name (`Station_x0020_Key`). | Open **List settings -> Columns -> click column**, check `&Field=...` in the browser URL bar. If it contains `_x0020_`, delete the column and recreate it with **zero spaces** (e.g., `StationKey`), then re-index it. |
| **SharePoint `Get items` stops at 100 rows or fails with 5,000-item LVT error** | Default `Top Count` in Power Automate `Get items` is `100`, OR the `Filter Query` filters on an unindexed column on a list with `> 5,000` rows. | Open the `Get items` action -> **Show advanced options** -> set **`Top Count = 5000`**. Verify the filtered column (`ReadingTimestampUTC`, `PruneBucketKey`, `StationKey`, `IsLatestReading`) is listed under **List settings -> Indexed columns**. |
| **SharePoint `_api/$batch` returns `400 Bad Request`** | Missing CRLF (`%0D%0A`) line breaks between multipart headers/body, wrong `boundary` header, missing `If-Match: *` on `MERGE`/`DELETE`, or unescaped quotes in `StationName`. | Check `varCRLF` uses `uriComponentToString('%0D%0A')`, every `MERGE`/`DELETE` has `If-Match: *`, `Content-Type` header on `Send_HTTP_Batch` matches `outputs('Compose_BatchBoundary')`, and `StationName`/`District` escape `"` with `replace(..., '"', '\"')`. |
| **Excel Online `HTTP 423 Locked`, `5 MB` payload limit, or `Run script` `429` throttling** | Someone has the `.xlsx` open in Excel Online, two flows wrote to the same workbook at once, a 48h prune was missed, or scripts fired faster than `3 calls / 10s`. | Close all Excel Online browser tabs for the staging workbooks; verify `FL2A` & `FL2B` both have `Concurrency Control = 1` and `Delay 4 seconds` before `Run script`; run `pruneStagingOlderThan48Hours.ts` manually in Excel Online if the table grew past 48h. |
| **`Parse JSON` fails: `Expected Number but got Null`** | One of the sensors reported `-9999.0` or `-`, so the Office Script returned `null` while Power Automate's auto-generated schema said `"type": "number"`. | Open `Parse_JSON` -> **Schema** -> replace `"type": "number"` with **`["number", "null"]`** on all nullable numeric fields (`rainT6Mm..rain1HrMm`, `waterLevelM`, `normalM`, `alertM`, `warningM`, `dangerM`, `distanceToDangerM`) using the exact schemas in Guide 03. |
| **Office Script does not appear in Power Automate `Run script` dropdown** | The script was saved in your personal `OneDrive/Documents/Office Scripts` folder instead of `Excel_Staging_Workbooks/Scripts/`, OR you picked `Run script` instead of `Run script from SharePoint library`. | In Power Automate, use **`Run script from SharePoint library`** (not `Run script`). In OneDrive/SharePoint, move the `.osts` file into `BCM-FloodTelemetry/Excel_Staging_Workbooks/Scripts/`. |
| **Power Platform DLP blocks `HTTP` action in `FL1` or `FL4`** | You typed a dynamic expression (like `concat(...)` or an item variable) inside the `HTTP` action's **URI** field instead of a literal static string. | Replace the dynamic URI with a `Switch` on `StateCode` where every branch has a hardcoded literal URI starting with `https://publicinfobanjir.water.gov.my/...`. |
| **Akamai returns `403` / `WAF_BLOCKED` soft-block interstitial** | Akamai Bot Manager flagged Azure SNAT cloud egress IP or headers; `FL4` logged `WAF_BLOCKED` and tripped `CircuitBreakerState = Open` after 3 failures. | Do **not** edit `FL1`. Open the state's PublicInfoBanjir URL in your corporate browser, press **`Ctrl+S` -> Webpage, HTML Only**, and drag the file into **`DropZone_Inbound`**. `FL1C` processes it automatically; `FL1` auto-probes `HalfOpen` after 2 hours. |
| **Child Flow `120s` timeout or `Run only users` connection error** | `FL3` waited on a loop/Teams step before responding (`Asynchronous response` wasn't `Off` or `Respond` wasn't Step 1), `Retry Policy` wasn't `None`, or `Run only users` stayed `Provided by run-only user`. | Make `Respond to a PowerApp or flow` (`Asynchronous response = Off`) **Action 1** in `FL3`; set **`Retry Policy = None`** on every `Run a Child Flow` action; open each child flow's Details page -> **Run only users -> Edit** -> bind every connector to its `CR_*_Tel` connection. |
| **`Delete file` fails in `FL1C` on `DropZone_Inbound`** | A Purview retention label (like `BCM-Telemetry-Immutable-1Yr`) was mistakenly applied to `DropZone_Inbound` or inherited by it. | Open `DropZone_Inbound` -> **Library settings -> Apply label to items in this list or library** -> set to **None** (clear the retention label). Only `Raw_Telemetry_Snapshots` should ever carry `BCM-Telemetry-Immutable-1Yr`. |
