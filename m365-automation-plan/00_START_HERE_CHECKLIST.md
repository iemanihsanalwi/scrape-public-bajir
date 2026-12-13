# PublicInfoBanjir M365 Automation Blueprint — Start Here Checklist

**Environment Scope:** Regulated Banking M365 Tenant (`Prod-BCM-FloodTelemetry` Managed Environment)  
**Target SharePoint Site:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry`  
**Selected Primary Architecture:** **Option B** (Power Automate `HTTP` Connector + SharePoint + Office Scripts) — `JHR` HTTP connectivity `CONFIRMED` (2026-12-13); production governance `PENDING APPROVAL`  
**Mandatory Operational Fallback:** **Option C** (`DropZone_Inbound` + Always-On `FL1C_DropZone_AutoIngest`)  
**Conditional Alternative:** **Option A** (Power BI `Web.Contents` + PA Bridge — only if `HTTP` connector is prohibited and PPU/Fabric + web refresh are approved)  
**Grounded Source Spec:** [`../00_DEVTOOLS_INSPECTION.md`](../00_DEVTOOLS_INSPECTION.md)

---

## 1. Current Program Status (POC vs. Validation vs. Governance)

| Workstream Category | Item | Status | Notes |
| :--- | :--- | :--- | :--- |
| **POC Completed** | Johor (`JHR`) Water-Level HTTP GET (`63,205 B`, `97` rows) | `CONFIRMED` (2026-12-13) | Power Automate `HTTP` connector returned `200 OK` with `normaltable1`, zero Akamai block. |
| **POC Completed** | Johor (`JHR`) Rainfall HTTP GET (`82,556 B`, `220` rows) | `CONFIRMED` (2026-12-13) | Power Automate `HTTP` connector returned `200 OK` with `normaltable1`, zero Akamai block. |
| **Pending Validation** | Station identity redesign (`CanonicalStationKey` + two-pass collision guard) | `REQUIRES VALIDATION` | Resolves observed `1832001`/`2027001`/`1835001` duplicate IDs and `"No Data"`/empty IDs. |
| **Pending Validation** | Updated Office Scripts correctness in Excel Online (`parseRainfallHtml.ts`, `parseWaterLevelHtml.ts`, `pruneStagingOlderThan48Hours.ts`) | `REQUIRES VALIDATION` | Must verify against captured 2026-12-13 JHR POC HTML inside Excel Online. |
| **Pending Validation** | Connectivity across remaining 15 states/FTs & repeated scheduled runs | `REQUIRES VALIDATION` | Only `JHR` single-shot GET is tested; long-term Akamai tolerance is unproven. |
| **Pending Validation** | SharePoint `$batch` upsert, `FL3` alerting, Copilot Studio OBO, Power BI Incremental Refresh, 16-state throughput | `REQUIRES VALIDATION` | Requires live M365 tenant execution & Wave 1 48-hour soak test. |
| **Pending Governance** | Production `HTTP` connector authorization & DLP Endpoint Filtering (`GATE-01`, `GATE-02`) | `PENDING APPROVAL` | Option C (`DropZone_Inbound`) can operate during CAB/InfoSec review. |
| **Pending Governance** | Power Automate Premium / Process licensing entitlement for unattended execution | `PENDING APPROVAL` | `HTTP` is a Premium connector (`250,000` actions/day on Process plan). |
| **Pending Governance** | Entra/Purview (`GATE-03`), AI Governance (`GATE-04`), CAB Cutover (`GATE-05`) | `PENDING APPROVAL` | Do not mark any gate approved without signed evidence. |

---

## 2. Canonical Endpoints (Zero Placeholders)

| Dataset | Canonical HTTP GET Endpoint | Required `Referer` Header | Observed `JHR` POC Size (2026-12-13) |
| :--- | :--- | :--- | :--- |
| **Rainfall (`Rainfall`)** | `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state={STATE_CODE}&district=ALL&station=ALL&loginStatus=0&language=0` | `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state={STATE_CODE}&type=NEGERI` | `82,556 B` uncompressed (`~9.4 kB` gzipped; `220` rows — `CONFIRMED`) |
| **Water Level (`WaterLevel`)** | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state={STATE_CODE}&district=ALL&station=ALL` | `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state={STATE_CODE}&type=NEGERI` | `63,205 B` uncompressed (`~6.6 kB` gzipped; `97` rows — `CONFIRMED`) |

> **Non-Negotiable Egress Rule:** Direct `fetch()` inside Excel Office Scripts is blocked (`fetch is not defined`, SharePoint-stored scripts block external calls, target returns no `Access-Control-Allow-Origin`). All external HTTP egress MUST flow through Option B (preferred primary, `PENDING APPROVAL`), Option C (`DropZone_Inbound` mandatory fallback), or Option A (conditional alternative).

---

## 3. InfoSec, DLP & CAB Sign-Off Gates (All `[ ] PENDING APPROVAL`)

| Gate ID | Review Authority | Required Approval Artifact | Hard Gate vs. Fallback | Target Sign-Off | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **GATE-01** | Enterprise InfoSec & Cyber Risk | Approved primary Option B egress + Akamai WAF risk memo + Option C fallback approval | Hard Gate for Prod Option B; **Option C `DropZone_Inbound`** proceeds with zero DLP change | Pre-Phase 1 | `[ ] PENDING APPROVAL` |
| **GATE-02** | Power Platform CoE / DLP Admin | `Prod-BCM-FloodTelemetry` Managed Environment DLP policy (`Allow: https://publicinfobanjir.water.gov.my/*`, `Deny: *`) + ALM static-URI CI check + Process license allocation | Hard Gate for Option B `HTTP` connector | Pre-Phase 3 | `[ ] PENDING APPROVAL` |
| **GATE-03** | M365 Identity & Purview Admin | Entra ID groups (`SG-FloodTel-*`), custom SharePoint `Contribute-NoDelete` role, Purview Retention Label (`BCM-Telemetry-Immutable-1Yr`) on `Raw_Telemetry_Snapshots`, standard Contribute on `DropZone_Inbound` | Hard Gate before production telemetry storage | Pre-Phase 2 | `[ ] PENDING APPROVAL` |
| **GATE-04** | AI Governance & Model Risk | Copilot Studio `Authenticate with Microsoft` OBO check, General Knowledge OFF, Web Search OFF, deterministic SharePoint-only grounding audit | Hard Gate before exposing Copilot Studio agent to BCM analysts | Pre-Phase 5 | `[ ] PENDING APPROVAL` |
| **GATE-05** | Change Advisory Board (CAB) | Completed regression test report (`07_TESTING_AUDIT_AND_ROLLOUT.md`) + Wave 1 (`JHR`, `PHG`, `TRG`, `KEL`) 48-hour soak sign-off | Hard Gate before Wave 2/3 state expansion | Post-Wave 1 | `[ ] PENDING APPROVAL` |

---

## 4. Licensing Matrix (Standard vs. Premium)

| Capability | Standard M365 E3/E5 | Additional License Required | Mapping to Ingestion Options |
| :--- | :--- | :--- | :--- |
| SharePoint Online Lists & Libraries, Purview Retention | Included | None (E5 recommended for advanced Purview auto-labeling) | Required by Options B, C, A |
| Excel Online (Business) + Office Scripts (`Run script`) | Included (M365 E3/E5) | 2 dedicated dataset service accounts (`svc-floodtel-rf`, `svc-floodtel-wl`) giving `3,200` `Run script` calls/day combined (`1,600`/account) | Required by Options B, C, A |
| Power Automate Standard Connectors (SharePoint, Excel, Teams, Outlook, Forms) | Included | None | Sufficient for **Option C** |
| Power Automate `HTTP` Connector (**Option B Primary**) | **Not Included (`CONFIRMED`)** | **Power Automate Premium** (per-user flow owner) or **Power Automate Process** (per-flow, `250,000` actions/day, recommended for unattended ops) — `PENDING APPROVAL` | Required for **Option B** |
| Power BI `Web.Contents` + Incremental Refresh | Pro included in E5 (or standalone Pro) | **Power BI Pro** (`8` scheduled refreshes/day) or **Power BI PPU / Fabric** (`48` scheduled refreshes/day) | Reporting (Options B/C) & Conditional **Option A** |
| Copilot Studio Agent (Teams Channel) | Consumption / Tenant Pack | **Copilot Studio capacity pack** + M365 Copilot / Teams user entitlement | Phase 1 Agent (`05_COPILOT_STUDIO_AND_FORMS.md`) |
| Power Apps Canvas App (Analyst Verification Workbench) | Standard SharePoint connector included | None (Microsoft Forms requires zero extra licensing) | Phase 1 Verification (`05_COPILOT_STUDIO_AND_FORMS.md`) |

---

## 5. Phased Implementation Checklist

### Phase 0: Environment, RBAC & DLP Foundation
- [ ] Provision isolated Managed Environment `Prod-BCM-FloodTelemetry` with Maker RBAC locked to CI/CD service principal and `SG-FloodTel-Admins`.
- [ ] Create Entra ID security groups: `SG-FloodTel-Admins`, `SG-FloodTel-ServiceAccounts` (`svc-floodtel-rf`, `svc-floodtel-wl`), `SG-FloodTel-BCM-Analysts`, `SG-FloodTel-ExecReadOnly`.
- [ ] Create SharePoint Team Site `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` with Private access and sensitivity label `Internal-Operational-Banking`.
- [ ] Create custom SharePoint permission level `Contribute-NoDelete` and assign to `SG-FloodTel-ServiceAccounts` on `Raw_Telemetry_Snapshots`; apply Purview `BCM-Telemetry-Immutable-1Yr`. Leave `DropZone_Inbound` without retention lock.
- [ ] Obtain **GATE-01**, **GATE-02**, **GATE-03** approvals and confirm Power Automate Process/Premium license for Option B (`FL1`).

### Phase 1: Data Model, SharePoint Lists & Staging Workbooks
- [ ] Provision `Raw_Telemetry_Snapshots`, `Excel_Staging_Workbooks`, and `DropZone_Inbound` per `02_DATA_MODEL_AND_STORAGE.md`.
- [ ] Upload `FloodTelemetry_Rainfall_Staging.xlsx` (`tblRainfallReadings`, 28 cols) and `FloodTelemetry_WaterLevel_Staging.xlsx` (`tblWaterLevelReadings`, 29 cols) with `@` Text columns (`CompositeKey`, `StationKey`, `StationID`, `IngestDate`, etc.).
- [ ] Provision SharePoint Lists (`State_Config`, `Stations_Master`, `Rainfall_Readings_Log`, `WaterLevel_Readings_Log`, `Alert_Review_Queue`, `Pipeline_Audit_Log`) using `CanonicalStationKey` (`Title`), indexed `ReadingTimestampUTC`, and `<= 17` indexed columns per list.
- [ ] Pre-seed 16 rows in `State_Config` (`IsEnabled = No` initially, except Wave 1) and corporate branch mapping in `Stations_Master`.

### Phase 2: Office Scripts Deployment & POC Regression Verification
- [ ] Save `parseRainfallHtml.ts`, `parseWaterLevelHtml.ts`, and `pruneStagingOlderThan48Hours.ts` from `03_OFFICE_SCRIPTS_BLUEPRINT.md` into `Excel_Staging_Workbooks/Scripts/`.
- [ ] Verify zero `fetch()`, zero `any`, `table.clearFilters()`, single-column 15,000-row reads (`CompositeKey` / `IngestDate`), `setNumberFormat("@")` before `addRows(-1, chunk)`, and void return on `addRows`/`deleteRowsAt`.
- [ ] Execute full regression matrix (`07_TESTING_AUDIT_AND_ROLLOUT.md`: `ID-01..04`, `RF-QUALITY-01`, `RF-MAPPING-01`, `RF-PARSE-01`, `WL-THRESHOLD-01..02`, `WL-QUALITY-01`, `HTML-01..02`, `WAF-01..02`, `DEDUP-01..02`, `AUDIT-01`, `FRESHNESS-01`, `PERF-01`, `PRUNE-01`) against actual 2026-12-13 JHR POC HTML inside Excel Online.

### Phase 3: Power Automate Cloud Flows
- [ ] Create dedicated per-dataset Connection References (`CR_SharePoint_*_Tel`, `CR_Excel_*_Tel`, `CR_Teams_Tel`, `CR_Outlook_Tel`, `CR_HTTP_Tel`).
- [ ] Deploy Solution Child Flows (`FL1`, `FL1C`, `FL2A`, `FL2B`, `FL3`, `FL4`, `FL5`) using `StationKey` (`CanonicalStationKey`) for upserts, deactivation, and open-alert dedup.
- [ ] Verify **Run only users** embedded connections, **`Retry Policy = None`** on all `Run a Child Flow` actions, **`Top Count = 5000`** on all `Get items`, Option B static-URI ALM check, and 7-class HTTP/WAF error handling in `FL4`.

### Phase 4: Copilot Studio & Analyst Verification Forms
- [ ] Build Microsoft Form and Power Apps Canvas app (`?alertItemId=...&stationKey=...`) and `FL_Forms_Alert_Verification`.
- [ ] Configure Copilot Studio Agent (`BCM Flood Risk Advisor`) with Entra OBO, General Knowledge OFF, Web Search OFF, updated System Instructions, and the 4 `StationKey`-based Agent Flow tools (`GATE-04`).

### Phase 5: Power BI Semantic Model & Executive Reporting
- [ ] Publish `FloodTelemetry_Executive.pbix` star-schema model (`Dim_Station[StationKey]`, `Dim_CoLocatedSite[CoLocatedSiteKey]`, `OData.Feed` Incremental Refresh on indexed `ReadingTimestampUTC`).
- [ ] Verify collision-safe counts, `Co-Located 1Hr Rainfall (mm)`, and quality measures (`Partial Sensor Failure Stations`, `Stale Reading Stations`, `Unconfigured or Uncertain Threshold Stations`).

### Phase 6: 16-State Rollout & Production Cutover
- [ ] Execute Wave 1 (`JHR`, `PHG`, `TRG`, `KEL`) 48-hour soak test -> obtain **GATE-05** CAB approval.
- [ ] Enable Wave 2 (`SEL`, `WLH`, `PTJ`, `NSN`, `MLK`, `PRK`) -> Wave 3 (`PLS`, `KDH`, `PNG`, `SRK`, `SAB`, `WLP`).

---

## 6. 16-State Rollout Order & Exit Criteria

| Wave | State Code | State / Federal Territory Name | Priority Rationale | Baseline / Surge Cadence | Wave Exit Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wave 1** | `JHR` | Johor | HTTP POC baseline (`82,556 B` RF / `220` rows; `63,205 B` WL / `97` rows `CONFIRMED`); contains `1832001`/`2027001`/`1835001` collisions, `2430002`, `1534013`, `1436401`, `2626401`, `0460031WL` | 60m / 30m | 48h continuous runs; `>= 99%` `OK` parse rate; 0 Akamai false-positive blocks; 0 silent collisions; 0 duplicate `CompositeKey` rows |
| **Wave 1** | `PHG` | Pahang | High-severity East Coast monsoon basin & regional banking hubs | 60m / 30m | Same as above + verify zero new unmapped HTML anomalies |
| **Wave 1** | `TRG` | Terengganu | High-severity East Coast monsoon flood corridor | 60m / 30m | Same as above |
| **Wave 1** | `KEL` | Kelantan | High-severity East Coast monsoon flood basin | 60m / 30m | Same as above |
| **Wave 2** | `SEL` | Selangor | Highest commercial branch & data-center concentration | 60m / 30m | End-to-end 16-state cycle `< 12 min`; SharePoint `429` `< 1%`; Excel `< 3 MB` |
| **Wave 2** | `WLH` | WP Kuala Lumpur | HQ, treasury operations, Klang Valley flash-flood exposure | 60m / 30m | Same as above |
| **Wave 2** | `PTJ` | WP Putrajaya | Administrative corridor adjacent to Selangor/Langat basin | 60m / 30m | Same as above |
| **Wave 2** | `NSN` | Negeri Sembilan | Central-South corridor & Linggi basin exposure | 60m / 30m | Same as above |
| **Wave 2** | `MLK` | Melaka | West-South coastal & branch network coverage | 60m / 30m | Same as above |
| **Wave 2** | `PRK` | Perak | Major Perak River basin & northern commercial hubs | 60m / 30m | Same as above |
| **Wave 3** | `PLS` | Perlis | Northern monsoon corridor | 60m / 60m | `Run script` calls `<= 384/acct/day` (hourly) or `<= 768/acct/day` (surge); 0 LVT errors |
| **Wave 3** | `KDH` | Kedah | Northern Muda/Kedah basins & leading-zero IDs | 60m / 60m | Same as above |
| **Wave 3** | `PNG` | Pulau Pinang | Northern industrial & banking hub | 60m / 60m | Same as above |
| **Wave 3** | `SRK` | Sarawak | East Malaysia high-station-count basins | 60m / 60m | Verify Column-0 Excel read `< 2.5 MB` and `PruneBucketKey` `<= 2,400` rows/query |
| **Wave 3** | `SAB` | Sabah | East Malaysia flood basins | 60m / 60m | Same as above |
| **Wave 3** | `WLP` | WP Labuan | Federal Territory offshore financial center coverage | 60m / 60m | Same as above |
