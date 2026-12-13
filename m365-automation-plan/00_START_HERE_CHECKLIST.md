# PublicInfoBanjir M365 Automation Blueprint — Start Here Checklist

**Environment Scope:** Regulated Banking M365 Tenant (`Prod-BCM-FloodTelemetry` Managed Environment)  
**Target SharePoint Site:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry`  
**Phase 1 Stack:** Power Automate, Microsoft Copilot Studio, SharePoint Online, Excel Online (Business) + Office Scripts, Microsoft Forms / Power Apps, Microsoft Teams / Outlook, Power BI  
**Grounded Source Spec:** [`../00_DEVTOOLS_INSPECTION.md`](../00_DEVTOOLS_INSPECTION.md)

---

## 1. Verified Canonical Endpoints (Zero Placeholders)

| Dataset | Canonical HTTP GET Endpoint | Required `Referer` Header | Expected Size (`JHR`) |
| :--- | :--- | :--- | :--- |
| **Rainfall (`Rainfall`)** | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state={STATE_CODE}&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state={STATE_CODE}&type=NEGERI` | `~9.4 kB` gzipped (`text/html; charset=UTF-8`) |
| **Water Level (`WaterLevel`)** | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state={STATE_CODE}&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state={STATE_CODE}&type=NEGERI` | `~6.6 kB` gzipped (`text/html; charset=UTF-8`, WP page ID `5342`) |

> **Non-Negotiable Egress Rule:** Direct `fetch()` inside Excel Office Scripts is blocked (`fetch is not defined`, SharePoint-stored scripts block external calls, target returns no `Access-Control-Allow-Origin`). All external HTTP egress MUST flow through one of the three InfoSec-approved boundaries in `01_ARCHITECTURE_AND_DLP_DECISIONS.md` (Option A Power BI Bridge, Option B DLP-Filtered HTTP Connector, or Option C SharePoint `DropZone_Inbound`).

---

## 2. InfoSec, DLP & CAB Sign-Off Gates

| Gate ID | Review Authority | Required Approval Artifact | Hard Gate vs. Fallback | Target Sign-Off | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GATE-01** | Enterprise InfoSec & Cyber Risk | Approved egress option (Option A, B, or C) + Akamai WAF risk memo | Hard Gate for Prod Option A/B; **Option C `DropZone_Inbound`** proceeds immediately with zero DLP change | Pre-Phase 1 | `[ ] Pending` |
| **GATE-02** | Power Platform CoE / DLP Admin | `Prod-BCM-FloodTelemetry` Managed Environment DLP policy (`Allow: https://publicinfobanjir.water.gov.my/*`, `Deny: *` if Option B; standard connectors only if Option A/C) + ALM static-URI check | Hard Gate for Option B HTTP connector | Pre-Phase 3 | `[ ] Pending` |
| **GATE-03** | M365 Identity & Purview Admin | Entra ID groups (`SG-FloodTel-*`), custom SharePoint `Contribute-NoDelete` role, Purview Retention Label (`BCM-Telemetry-Immutable-1Yr`) on `Raw_Telemetry_Snapshots`, standard Contribute on `DropZone_Inbound` | Hard Gate before production telemetry storage | Pre-Phase 2 | `[ ] Pending` |
| **GATE-04** | AI Governance & Model Risk | Copilot Studio `Authenticate with Microsoft` OBO check, General Knowledge OFF, Web Search OFF, deterministic SharePoint-only grounding audit | Hard Gate before exposing Copilot Studio agent to BCM analysts | Pre-Phase 5 | `[ ] Pending` |
| **GATE-05** | Change Advisory Board (CAB) | Completed synthetic fixture test report (`07_TESTING_AUDIT_AND_ROLLOUT.md`) + Wave 1 (`JHR`, `PHG`, `TRG`, `KEL`) 48-hour soak sign-off | Hard Gate before Wave 2/3 state expansion | Post-Wave 1 | `[ ] Pending` |

---

## 3. Licensing Matrix (Standard vs. Premium)

| Capability | Standard M365 E3/E5 | Additional License Required | Mapping to Ingestion Options |
| :--- | :--- | :--- | :--- |
| SharePoint Online Lists & Libraries, Purview Retention | Included | None (E5 recommended for advanced Purview auto-labeling) | Required by Options A, B, C |
| Excel Online (Business) + Office Scripts (`Run script`) | Included (M365 E3/E5) | 2 dedicated dataset service accounts (`svc-floodtel-rf`, `svc-floodtel-wl`) giving `3,200` `Run script` calls/day combined (`1,600`/account) | Required by Options A, B, C |
| Power Automate Standard Connectors (SharePoint, Excel, Teams, Outlook, Forms) | Included | None | Sufficient for **Option C** |
| Power Automate `HTTP` Connector (Option B) | **Not Included** | **Power Automate Premium** (per user/service account) or **Power Automate Process** (per flow, recommended for service-principal ops) | Required for **Option B** |
| Power BI `Web.Contents` + `Run a query against a dataset` + Incremental Refresh | Pro included in E5 (or standalone Pro) | **Power BI Pro** (max **8** scheduled refreshes/day) or **Power BI PPU / Fabric F-SKU** (max **48** scheduled refreshes/day) | Required for **Option A** & Option B/C Reporting |
| Copilot Studio Agent (Teams Channel) | Consumption / Tenant Pack | **Copilot Studio capacity pack** (messages) + M365 Copilot / Teams user entitlement | Phase 1 Agent (`05_COPILOT_STUDIO_AND_FORMS.md`) |
| Power Apps Canvas App (Analyst Verification Workbench) | Standard connectors (SharePoint) included in M365 E3/E5 | None (uses SharePoint Lists directly; Microsoft Forms requires zero extra licensing) | Phase 1 Verification (`05_COPILOT_STUDIO_AND_FORMS.md`) |

---

## 4. Phased Implementation Checklist

### Phase 0: Environment, RBAC & DLP Foundation
- [ ] Provision isolated Managed Environment `Prod-BCM-FloodTelemetry` with Maker RBAC locked to CI/CD service principal and `SG-FloodTel-Admins`.
- [ ] Create Entra ID security groups: `SG-FloodTel-Admins`, `SG-FloodTel-ServiceAccounts` (`svc-floodtel-rf`, `svc-floodtel-wl`), `SG-FloodTel-BCM-Analysts`, `SG-FloodTel-ExecReadOnly`.
- [ ] Create SharePoint Team Site `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` with Private access and sensitivity label `Internal-Operational-Banking`.
- [ ] Create custom SharePoint permission level `Contribute-NoDelete` (View, Add, Edit, Open; **Deny Delete**) and assign to `SG-FloodTel-ServiceAccounts` on `Raw_Telemetry_Snapshots`.
- [ ] Apply Purview Retention Label `BCM-Telemetry-Immutable-1Yr` to `Raw_Telemetry_Snapshots` (disable delete/overwrite). Leave `DropZone_Inbound` **without** Purview retention lock so `FL1C_DropZone_AutoIngest` can purge processed files.
- [ ] Obtain **GATE-01** & **GATE-02** approval (deploy Option C immediately if Option B DLP exception is still in CAB review).

### Phase 1: Data Model, SharePoint Lists & Staging Workbooks
- [ ] Provision document libraries `Raw_Telemetry_Snapshots`, `Excel_Staging_Workbooks`, and non-immutable `DropZone_Inbound` per `02_DATA_MODEL_AND_STORAGE.md`.
- [ ] Upload `FloodTelemetry_Rainfall_Staging.xlsx` (`Rainfall_Staging` / `tblRainfallReadings`) and `FloodTelemetry_WaterLevel_Staging.xlsx` (`WaterLevel_Staging` / `tblWaterLevelReadings`) with `@` Text columns pre-formatted and 48-hour retention window.
- [ ] Provision SharePoint Lists (`State_Config`, `Stations_Master`, `Rainfall_Readings_Log`, `WaterLevel_Readings_Log`, `Alert_Review_Queue`, `Pipeline_Audit_Log`) with all required indexed columns (`<= 13` indexed columns per list, staying safely under the 20-column cap).
- [ ] Pre-seed all 16 rows in `State_Config` using the exact table in `02_DATA_MODEL_AND_STORAGE.md` (`IsEnabled = No` initially, except Wave 1).
- [ ] Pre-seed `Dim_Branch` / corporate branch proximity mapping in `Stations_Master` (`NearbyBranchCode`, `NearbyBranchName`, `BranchCriticality`).

### Phase 2: Office Scripts Deployment & Synthetic Fixture Verification
- [ ] Save `parseRainfallHtml.ts`, `parseWaterLevelHtml.ts`, and `pruneStagingOlderThan48Hours.ts` from `03_OFFICE_SCRIPTS_BLUEPRINT.md` into `Excel_Staging_Workbooks/Scripts/` (shared with `SG-FloodTel-ServiceAccounts` and `SG-FloodTel-Admins`).
- [ ] Verify zero `fetch()`, zero `any`, `table.clearFilters()` + `table.getColumnByName(...)` Column-0-only sliced reads, `setNumberFormat("@")` executed BEFORE `table.addRows(-1, ...)`, and no return value assigned from `addRows` or `deleteRowsAt`.
- [ ] Run synthetic fixture suite (`07_TESTING_AUDIT_AND_ROLLOUT.md`: Fixtures A, B, C) verifying leading-zero `0200012`, `-9999.0` sentinel nulling, `2626401` inverted threshold classification, tidal `2430411` (`Normal -0.40` valid MSL), `2626003` stray `</a>` & `GraphStationKey` correlation, unclosed `<td>`, WordPress footer table isolation, valid HTTP 200 + `_abck` pass-through, Akamai `WAF_BLOCKED` detection, and 48-hour table pruning.

### Phase 3: Power Automate Cloud Flows
- [ ] Create dedicated per-dataset Connection References: `CR_SharePoint_RF_Tel` (`svc-floodtel-rf`), `CR_SharePoint_WL_Tel` (`svc-floodtel-wl`), `CR_Excel_RF_Tel` (`svc-floodtel-rf`), `CR_Excel_WL_Tel` (`svc-floodtel-wl`), `CR_Teams_Tel`, `CR_Outlook_Tel`, plus `CR_HTTP_Tel` (Option B only) or `CR_PowerBI_Tel` (Option A only).
- [ ] Deploy Solution Child Flows:
  - `FL1_FloodTelemetry_Ingest_And_Archive` (Option B HTTP or Option A Power BI bridge)
  - `FL1C_DropZone_AutoIngest` (always-on Option C watching `DropZone_Inbound`)
  - `FL2A_Parse_And_Upsert_Rainfall` (`Concurrency = 1`, `CR_Excel_RF_Tel`, `CR_SharePoint_RF_Tel`, 80-op `$batch`)
  - `FL2B_Parse_And_Upsert_WaterLevel` (`Concurrency = 1`, `CR_Excel_WL_Tel`, `CR_SharePoint_WL_Tel`, 80-op `$batch`)
  - `FL3_Flood_Threshold_Alerting` (`Manually trigger a flow` with stringified `alertsJson`, Step 1 `Respond to a PowerApp or flow` `200 OK` with `Asynchronous response = Off`)
  - `FL4_WAF_Retry_And_DeadLetter`
  - `FL5_Daily_Rolling_Archive_And_Prune` (parallel RF/WL SharePoint 3-day sliding lookback across `PruneBucketKey` + 12h 48-hour Excel pruning)
- [ ] **Mandatory Child Flow `Run only users` Binding:** In every Solution Child Flow (`FL2A`, `FL2B`, `FL3`, `FL4`), edit **Run only users** and change every connection from `Provided by run-only user` to the fixed service Connection Reference (`CR_SharePoint_*_Tel`, `CR_Excel_*_Tel`, `CR_Teams_Tel`, `CR_Outlook_Tel`) so parent flows and triggers never fail on user-context delegation.
- [ ] **Mandatory Child Flow Timeout & Pagination Guard:** Set **`Retry Policy = None`** on every `Run a Child Flow` action (`FL1`, `FL1C`, `FL2A`, `FL2B`), and set **`Top Count = 5000`** on every SharePoint `Get items` action across `FL2A`, `FL2B`, `FL5`, and Copilot Agent Flows.
- [ ] Verify Option B ALM static-URI compliance (every `HTTP` action URI literal starts with `https://publicinfobanjir.water.gov.my/`) and `FL1C_DropZone_AutoIngest` end-to-end.

### Phase 4: Copilot Studio & Analyst Verification Forms
- [ ] Build Microsoft Form (`BCM Flood Event Verification & Risk Score`) with pre-filled URL parameter support (`ENV_FormQ1_AlertKeyId`, `ENV_FormQ2_StationId`), Power Apps Canvas verification app (`Param("alertItemId")`), and verification intake flow updating `Alert_Review_Queue`.
- [ ] Configure Copilot Studio Agent (`BCM Flood Risk Advisor`) with `Authenticate with Microsoft`, General Knowledge OFF, Web Search OFF, 16-state dictionary System Instructions, and the 4 deterministic SharePoint Agent Flows (`Top Count = 5000`) (`05_COPILOT_STUDIO_AND_FORMS.md`).
- [ ] Run security-trimming test verifying unauthorized users receive zero SharePoint results.

### Phase 5: Power BI Semantic Model & Executive Reporting
- [ ] Publish `FloodTelemetry_Executive.pbix` star-schema model (`Dim_State`, `Dim_Station`, `Dim_CoLocatedSite`, `Dim_Date`, `Dim_Branch`, `Fact_WaterLevel`, `Fact_Rainfall`, `Fact_AlertReviews`) to `BCM Flood Risk Analytics` workspace.
- [ ] Configure `OData.Feed` (`$select` + `$top=5000`) with Power BI Incremental Refresh (`RangeStart` / `RangeEnd`) for `Rainfall_Readings_Log` and `WaterLevel_Readings_Log` (`06_POWER_BI_REPORTING.md`).
- [ ] Verify `REMOVEFILTERS(Dim_Station)` DAX co-located rainfall measure and sensitivity label inheritance (`Internal-Operational-Banking`).

### Phase 6: 16-State Rollout & Production Cutover
- [ ] Execute Wave 1 (`JHR`, `PHG`, `TRG`, `KEL`) 48-hour soak test -> obtain **GATE-05** CAB approval.
- [ ] Enable Wave 2 (`SEL`, `WLH`, `PTJ`, `NSN`, `MLK`, `PRK`) and verify SharePoint `$batch` throughput & Excel lock telemetry.
- [ ] Enable Wave 3 (`PLS`, `KDH`, `PNG`, `SRK`, `SAB`, `WLP`) for full 16-state national coverage.

---

## 5. 16-State Rollout Order & Exit Criteria

All 16 verified Malaysian states and Federal Territories from `00_DEVTOOLS_INSPECTION.md` are rolled out in 3 controlled waves to monitor Akamai WAF tolerance, Office Scripts throughput, and SharePoint LVT stability.

| Wave | State Code | State / Federal Territory Name | Priority Rationale | Baseline Cadence | Monsoon Surge Cadence | Wave Exit Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Wave 1** | `JHR` | Johor | Grounding baseline (`~9.4 kB` RF, `~6.6 kB` WL); contains verified `2626401`/`2626003` & `2430002` anomalies | 60 min | 30 min | 48h continuous runs; `>= 99%` `OK` parse rate; 0 Akamai false-positive blocks; 0 duplicate `CompositeKey` rows |
| **Wave 1** | `PHG` | Pahang | High-severity East Coast monsoon flood basin & regional banking hubs | 60 min | 30 min | Same as above |
| **Wave 1** | `TRG` | Terengganu | High-severity East Coast monsoon flood corridor | 60 min | 30 min | Same as above |
| **Wave 1** | `KEL` | Kelantan | High-severity East Coast monsoon flood basin | 60 min | 30 min | Same as above |
| **Wave 2** | `SEL` | Selangor | Highest commercial branch & data-center concentration | 60 min | 30 min | End-to-end 16-state cycle `< 12 min`; SharePoint 429 rate `< 1%`; Excel workbook `< 3 MB` |
| **Wave 2** | `WLH` | Wilayah Persekutuan Kuala Lumpur | HQ, treasury operations, Klang Valley flash-flood exposure | 60 min | 30 min | Same as above |
| **Wave 2** | `PTJ` | Wilayah Persekutuan Putrajaya | Administrative corridor adjacent to Selangor/Langat basin | 60 min | 30 min | Same as above |
| **Wave 2** | `NSN` | Negeri Sembilan | Central-South corridor & Linggi basin exposure | 60 min | 30 min | Same as above |
| **Wave 2** | `MLK` | Melaka | West-South coastal & branch network coverage | 60 min | 30 min | Same as above |
| **Wave 2** | `PRK` | Perak | Major Perak River basin & northern commercial hubs | 60 min | 30 min | Same as above |
| **Wave 3** | `PLS` | Perlis | Northern monsoon corridor | 60 min | 60 min | Parallel `FL2A`/`FL2B` `Run script` calls `<= 384/account/day` (hourly) or `<= 768/account/day` (surge); 0 LVT errors |
| **Wave 3** | `KDH` | Kedah | Northern Muda/Kedah river basins & leading-zero station IDs | 60 min | 60 min | Same as above |
| **Wave 3** | `PNG` | Pulau Pinang | Northern industrial & banking hub | 60 min | 60 min | Same as above |
| **Wave 3** | `SRK` | Sarawak | East Malaysia major river basins (high station count ~280–350) | 60 min | 60 min | Same as above; verify Sarawak Column-0 Excel read `< 2 MB` and `PruneBucketKey` `<= 2,400` rows/query |
| **Wave 3** | `SAB` | Sabah | East Malaysia flood basins | 60 min | 60 min | Same as above |
| **Wave 3** | `WLP` | Wilayah Persekutuan Labuan | Federal Territory offshore financial center coverage | 60 min | 60 min | Same as above |
