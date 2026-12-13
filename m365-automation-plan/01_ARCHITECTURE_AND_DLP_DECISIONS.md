# Architecture, Egress Boundary & DLP Decisions

**Site:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry`  
**Power Platform Environment:** `Prod-BCM-FloodTelemetry` (Managed Environment)  
**Compliance Baseline:** Corporate Banking DLP, Entra ID RBAC, Microsoft Purview Audit & Retention  
**Architecture Status:** **Option B** selected as `PROPOSED` Preferred Primary Architecture (technical feasibility `CONFIRMED` on 2026-12-13 Johor HTTP POC; production DLP, licensing, and InfoSec governance `PENDING APPROVAL`). **Option C** retained as Mandatory Operational Fallback.

---

## 1. Evidence & Governance Separation (POC vs. Production Readiness)

A successful single-state HTTP proof-of-concept establishes **technical connectivity feasibility only**; it does **not** constitute production authorization.

| Dimension | Current Status | Evidence / Required Action |
| :--- | :--- | :--- |
| **Technical Feasibility (JHR HTTP GET)** | `CONFIRMED` (2026-12-13) | Power Automate `HTTP` connector retrieved HTTP `200` `text/html; charset=UTF-8` with `id='normaltable1'` for `JHR` Water Level (`63,205 B`, `97` rows) and `JHR` Rainfall (`82,556 B`, `220` rows) with zero Akamai block pages. |
| **16-State Connectivity & Sustained Cadence** | `REQUIRES VALIDATION` | Remaining 15 states/FTs, repeated 60-min / 30-min scheduled runs, and long-term Akamai WAF tolerance are untested. |
| **Parser & Downstream E2E Correctness** | `REQUIRES VALIDATION` | Updated Office Scripts (collision disambiguation, partial `-9999.0`, threshold anomalies) and SharePoint `$batch` ingestion require live M365 execution testing. |
| **Licensing Entitlement** | `PENDING APPROVAL` | `HTTP` is a **Premium** Power Automate connector; unattended production execution requires **Power Automate Premium** (owner) or **Power Automate Process** (per-flow, `250,000` actions/day; recommended for service-principal ops). |
| **Environment Permissions & DLP Policy** | `PENDING APPROVAL` | Managed Environment `Prod-BCM-FloodTelemetry` RBAC lock, Business-group `HTTP` Endpoint Filtering (`Allow: https://publicinfobanjir.water.gov.my/*`, `Deny: *`), and CI/CD static-URI check (`GATE-02`). |
| **InfoSec & Banking CAB Readiness** | `PENDING APPROVAL` | Formal `GATE-01`..`GATE-05` sign-offs (`00_START_HERE_CHECKLIST.md`) required before Wave 1/2/3 production cutover. |

---

## 2. End-to-End Compliant Architecture (`PROPOSED`)

External egress is strictly isolated from internal parsing, storage, alerting, and AI grounding. Raw HTML is never parsed in-flight with `xml()`/`xpath()` and never fetched from Office Scripts (`fetch is not defined` in Power Automate). **Option B** is the preferred automated primary ingestion path. **Option C** uses a dedicated non-immutable `DropZone_Inbound` library and always-on `FL1C_DropZone_AutoIngest` as a mandatory operational fallback, avoiding Purview delete locks and avoiding manual flow edits in the locked Managed Environment.

```mermaid
flowchart TD
    EXT["External Source: publicinfobanjir.water.gov.my behind Akamai CDN/WAF"]

    subgraph EGRESS["External Egress Boundary"]
        OPTB["PRIMARY (Option B - JHR HTTP POC Confirmed / Prod Pending Approval): PA HTTP Connector + Static-URI DLP Allowlist + Jitter Loop"]
        OPTC["MANDATORY FALLBACK (Option C - Zero DLP): DropZone_Inbound Library + Always-On FL1C_DropZone_AutoIngest"]
        OPTA["CONDITIONAL ALTERNATIVE (Option A): Power BI Web.Contents + PA ExecuteQueries Bridge"]
    end

    subgraph M365["Corporate Banking M365 Tenant Boundary - Entra ID RBAC + Purview"]
        SP_RAW["SharePoint Library: Raw_Telemetry_Snapshots (Purview 1-Yr Immutable Lock)"]
        PA_INGEST["Power Automate FL1 & FL4: Ingestion, 7-Class HTTP/WAF Gate, Retry, Audit"]
        PA_RF["Power Automate FL2A: Rainfall Parse & SP $batch Upsert (svc-floodtel-rf)"]
        PA_WL["Power Automate FL2B: WaterLevel Parse & SP $batch Upsert (svc-floodtel-wl)"]
        EXCEL_RF["Excel Rainfall Staging + parseRainfallHtml.ts (48h Buffer)"]
        EXCEL_WL["Excel WaterLevel Staging + parseWaterLevelHtml.ts (48h Buffer)"]
        SP_LISTS["SharePoint Lists: State_Config, Stations_Master (CanonicalStationKey), Logs, Alert_Review_Queue, Pipeline_Audit_Log"]
        PA_ALERT["Power Automate FL3: Non-Blocking 200 OK Child Flow & Identity/Threshold-Gated Alerts"]
        TEAMS["Teams Adaptive Cards (Deep Links) & Outlook High-Importance Mail"]
        FORMS["Power Apps Workbench & Pre-Filled Forms: Analyst Risk Scoring"]
        COPILOT["Copilot Studio: BCM Flood Risk Advisor (Entra OBO + SharePoint Only)"]
        PBI["Power BI Executive Model: OData Incremental Refresh & Star-Schema DAX"]
    end

    EXT -->|"HTTPS GET + Referer + Nav Headers"| OPTB
    EXT -->|"Authorized Workstation Ctrl+S"| OPTC
    EXT -->|"HTTPS GET (Only if HTTP Blocked)"| OPTA

    OPTB -->|"Raw HTML Snapshot"| PA_INGEST
    OPTC -->|"Auto-Detect Dataset & State (GraphStationKey)"| PA_INGEST
    OPTA -->|"ExecuteQueries Rows"| PA_INGEST

    PA_INGEST -->|"Archive Immutable HTML"| SP_RAW
    PA_INGEST -->|"WAF / Drift / Quarantine Logs"| SP_LISTS
    PA_INGEST -->|"Run Child Flow (Retry=None)"| PA_RF
    PA_INGEST -->|"Run Child Flow (Retry=None)"| PA_WL

    PA_RF -->|"Run script (max 5MB)"| EXCEL_RF
    EXCEL_RF -->|"Normalized JSON + Quarantine/Reject Counts"| PA_RF
    PA_RF -->|"80-Op $batch Upsert (By StationKey)"| SP_LISTS

    PA_WL -->|"Run script (max 5MB)"| EXCEL_WL
    EXCEL_WL -->|"Normalized JSON + Quarantine/Reject Counts"| PA_WL
    PA_WL -->|"80-Op $batch Upsert (By StationKey)"| SP_LISTS

    PA_RF -->|"Stringified alertsJson (200 OK Immediate)"| PA_ALERT
    PA_WL -->|"Stringified alertsJson (200 OK Immediate)"| PA_ALERT
    PA_ALERT -->|"Deduplicated Card + Pre-Filled Links"| TEAMS
    PA_ALERT -->|"Open Incident State (By StationKey)"| SP_LISTS

    FORMS -->|"Analyst Risk Score & Sign-Off"| SP_LISTS
    SP_LISTS -->|"Indexed Top=5000 Queries"| COPILOT
    SP_LISTS -->|"OData.Feed Incremental Refresh"| PBI
```

---

## 3. External Ingestion Boundary: Option Decision Matrix

| Evaluation Dimension | **Option B (Preferred Primary — `PROPOSED`)**: Power Automate `HTTP` Connector + Endpoint Filtering | **Option C (Mandatory Operational Fallback — `PROPOSED`)**: `DropZone_Inbound` + Always-On `FL1C` | **Option A (Conditional Alternative — `PROPOSED`)**: Power BI `Web.Contents` + PA Bridge |
| :--- | :--- | :--- | :--- |
| **Role in Blueprint** | **Preferred Primary Automated Architecture** (`JHR` HTTP connectivity `CONFIRMED`; production DLP/licensing/InfoSec `PENDING APPROVAL`). | **Mandatory Always-On Operational Fallback** for Akamai blocking, HTTP failures, extended outages, Day-1 operation during CAB review, and controlled manual recovery. | **Conditional Alternative Only** when `HTTP` connector use is prohibited by InfoSec, Power BI licensing (`PPU`/`Fabric`) supports required refresh cadence, Power BI Service external web access is approved, and data lineage/audit rules are met. |
| **Mechanism** | Power Automate `HTTP` action issues `GET` requests sequentially across 16 states using static-URI `Switch` branches (`WaterLevel` first, jitter delay, then `Rainfall`), archives raw HTML to `Raw_Telemetry_Snapshots`, then invokes parallel `FL2A` & `FL2B` child flows. | Duty analyst drags browser-saved HTML (`Ctrl+S` with any filename) into flat, OneDrive-synced `DropZone_Inbound` (non-immutable). Always-on `FL1C_DropZone_AutoIngest` auto-detects dataset and resolves `StateCode` via `GraphStationKey` in `Stations_Master`, archives to `Raw_Telemetry_Snapshots`, deletes from `DropZone_Inbound`, and invokes `FL2A`/`FL2B`. | Power BI Service executes hardened Power Query `Web.Contents` (`RelativePath` + `Query` + Anonymous auth) for Water Level and Rainfall; Power Automate runs `Run a query against a dataset` (`ExecuteQueries`), normalizes column keys, and calls `FL2A`/`FL2B` SharePoint `$batch` scope. |
| **Raw HTML Audit Evidence** | **Full (`CONFIRMED` mechanism):** Captures byte-exact raw HTML response (`text/html; charset=UTF-8`) in immutable `Raw_Telemetry_Snapshots` before parsing. | **Full:** Captures exact browser-saved HTML files into immutable `Raw_Telemetry_Snapshots`. | **Partial / Weak:** Power Query parses HTML directly in M; does not preserve verbatim raw HTML bytes in SharePoint unless separately exported. |
| **Refresh Cadence** | Supports `60-min` hourly baseline (`24/day`) and `30-min` monsoon surge (`48/day`); avoids Power BI scheduled refresh dependency. | Event-driven on analyst upload (4x/day baseline or hourly during surge/outage). | **Pro:** max `8`/day (3h). **PPU/Fabric:** max `48`/day (30m). |
| **DLP & InfoSec Governance** | **Pending Approval:** Requires `HTTP` connector in Business DLP group with Endpoint Filtering (`Allow: https://publicinfobanjir.water.gov.my/*`, `Deny: *`) and static-URI ALM check. | **Zero DLP Change:** Uses 100% standard SharePoint + Excel Online connectors. | **Medium:** `HTTP` connector stays Blocked; requires InfoSec approval for Power BI Service outbound web access. |
| **Licensing** | **Power Automate Premium** (per-user owner) or **Power Automate Process** (per-flow, `250,000` actions/day, recommended). | Standard M365 E3/E5 only. | Power BI Pro (`8/day`) or PPU/Fabric (`48/day`) + Standard PA. |

---

## 4. Critical Power Platform DLP Caveat (Option B Governance)

Per Microsoft Learn documentation for **Power Platform Connector Endpoint Filtering** (`CONFIRMED` platform rule):
1. Endpoint filtering supports `HTTP`, `HTTP with Microsoft Entra ID`, and `HTTP Webhook` with ordered `Allow`/`Deny` rules ending in `*`.
2. **Design-Time Static Evaluation Limitation:** DLP endpoint filtering **only inspects static URLs entered directly in the action designer**. It **does NOT inspect** dynamic expressions (`concat(...)`), workflow variables, `Compose` outputs, or Environment Variables evaluated at runtime.

### Mandatory Banking Mitigations for Option B
1. **Static Literal URIs Only in `HTTP` Actions:** Flow 1 uses a `Switch` on `StateCode` (16 explicit branches for Water Level + 16 for Rainfall) where every `HTTP` action's `URI` field is a **static hardcoded literal**, e.g. `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0`. Power Platform DLP evaluates all 32 endpoints deterministically at design time.
2. **DLP Policy Rule Order in `Prod-BCM-FloodTelemetry`:**
   - Rule 1: `Allow` -> `https://publicinfobanjir.water.gov.my/*`
   - Rule 2: `Deny` -> `*`
3. **Locked Maker RBAC:** In Managed Environment `Prod-BCM-FloodTelemetry`, no human business user has Maker rights; only the CI/CD Deployment Service Principal (`SG-FloodTel-Admins` via PR approval) can deploy or edit flows.
4. **Automated ALM Definition Check:** Pre-deployment CI check inspects exported `definition.json` and fails the build if any `Http` action `inputs.uri` contains `@` (dynamic expression) or does not match `^https://publicinfobanjir\.water\.gov\.my/`.

---

## 5. Verified M365 Platform Limits & Mitigations

| Platform Component | Microsoft Learn Limit (`CONFIRMED` vs. `REQUIRES VALIDATION`) | Failure Mode if Unmitigated | Architectural Mitigation in This Plan |
| :--- | :--- | :--- | :--- |
| **Office Scripts (`fetch`)** | `fetch()` blocked in Power Automate (`fetch is not defined`); SharePoint scripts block external calls (`CONFIRMED`) | Runtime exception on first call | Strictly zero `fetch()` in Office Scripts; scripts accept `rawHtml: string` input only. |
| **Office Scripts Payload & Workbook Size** | **5 MB** workbook request/response limit; **25 MB** max `.xlsx` file size for Excel Online connector (`CONFIRMED`); parameter cap `~28.6 MB` (`REQUIRES VALIDATION` in target tenant) | Reading all 28–29 columns across 14 days exceeds 5 MB payload limit | **48-hour Excel staging retention** (`pruneStagingOlderThan48Hours.ts` every 12h keyed on `IngestDate`) + read **ONLY** `CompositeKey` column via `table.getColumnByName("CompositeKey")` in `15,000`-row slices (`~2.1 MB` max at 48h). |
| **Office Scripts Timeout & Rate** | **120s** synchronous timeout; **3 calls / 10 seconds** (`RunScriptProd`); **1,600 calls / user / day** (resets 00:00 UTC) (`CONFIRMED`) | Gateway timeout (`>1,000`-row `deleteRowsAt`) or HTTP `429` throttling | Split `FL2A` (`svc-floodtel-rf`) and `FL2B` (`svc-floodtel-wl`) = **3,200 calls/day** combined (`768`/acct at 30m surge); 4s pacing delay; bulk delete via `getEntireRow().delete(up)` + 1-row `deleteRowsAt(0,1)` guard. |
| **Excel Online Connector** | **Up to 6-min** file lock; **no concurrent writes** to same workbook (`CONFIRMED`) | Lock conflicts & `429` errors | Separate workbooks (`Rainfall` vs `WaterLevel`) accessed by separate flows (`FL2A` `Concurrency=1`, `FL2B` `Concurrency=1`). |
| **SharePoint List Views & Connector** | **5,000-item** List View Threshold (LVT); **20** max user-created indexed columns; **600 actions/min/connection** (`CONFIRMED`); default `100`-item `Get items` cap & REST `$batch` `< 2 MB` (`REQUIRES VALIDATION`) | Unindexed `ReadingTimestampUTC` or `PartitionDate` queries hit LVT at `>5,000` rows; default `Top 100` truncates queries | Index `ReadingTimestampUTC` (fixes Power BI Incremental Refresh LVT), `Top Count = 5000`, **80-op REST `_api/$batch`**, and Flow 5 3-day lookback × 16 states × 6 `PruneBucketKey` buckets (`<= 2,400` rows/query). |
| **Power Automate `HTTP` Licensing** | Premium connector requiring **Power Automate Premium** (owner) or **Power Automate Process** (`250,000` daily actions per flow) (`CONFIRMED`) | Unlicensed flow fails compliance or hits action limits | Allocate **Power Automate Process** license to `FL1_FloodTelemetry_Ingest_And_Archive` (`PENDING APPROVAL`). |
| **Child Flow Timeouts** | `Run a Child Flow` synchronous timeout **120s** (`REQUIRES VALIDATION` per-tenant); default retry re-triggers blocked flows | Synchronous blocking approval actions inside `FL3` deadlock alerts | Step 1 of `FL3` is `Respond to a PowerApp or flow` (`200 OK`, `Asynchronous response = Off`); set `Retry Policy = None` on all `Run a Child Flow` actions. |
| **Power BI Scheduled Refresh & Query** | **8/day** (Pro) vs **48/day** (PPU/Fabric) (`CONFIRMED`); `ExecuteQueries` limits (`100k` rows / `15 MB`, `REQUIRES VALIDATION`) | Stale refresh or multi-hour refresh timeout | Option B/C Reporting uses `OData.Feed` (`$select`, `$top=5000`) + **Incremental Refresh** against indexed `ReadingTimestampUTC`. |

---

## 6. Akamai WAF Error-Detection & Resilience Strategy

`00_DEVTOOLS_INSPECTION.md` confirms Akamai CDN/WAF (`Akamai-GRN`, `X-Akamai-Transformed`, `Server-Timing: ak_p`), `aras-air-data` emits `Set-Cookie: qtrans_front_language=my`, and both endpoints set `Cache-Control: no-store, no-cache, max-age=0`. Valid HTTP `200` pages may include `/_abck` Bot Manager and mRUM scripts alongside `normaltable1`, whereas HTTP `200` error/maintenance shells omit `normaltable1` or its station row markup.

| Failure / Outcome Class | Detection Rule (`FL1` & `FL4` + Office Scripts) | Automated Response |
| :--- | :--- | :--- |
| **`OK` (Valid Telemetry)** | `statusCode == 200` AND `normaltable1` present AND station row markup (`data-th='No'` for RF; `class='item'` for WL) present | Archive verbatim HTML in `Raw_Telemetry_Snapshots`, then invoke `FL2A`/`FL2B`. Never block valid `200` pages containing `_abck` alongside `normaltable1`. |
| **`WAF_BLOCKED`** | `statusCode == 403`, OR `statusCode == 200` missing `normaltable1` with Akamai indicators (`access denied`, `reference #`, `_abck`, `edgesuite.net`, `just a moment`) | Exponential jittered backoff (`15s -> 45s -> 120s`), archive to `Quarantine/`, log to `Pipeline_Audit_Log`, increment `ConsecutiveFailures` (`>= 3` opens circuit breaker for 2h auto-probe), alert Ops for Option C `DropZone_Inbound`. |
| **`RATE_LIMITED`** | `statusCode == 429` | Honor `Retry-After` / `retry-after` safely via `isInt()` (falling back if HTTP-date), backoff `FL4`, log `RATE_LIMITED`. |
| **`TIMEOUT`** | Connector timeout (`statusCode == 408` or null/connection timeout action failure) | Backoff `FL4` (3 retries), log `TIMEOUT`, increment `ConsecutiveFailures`. |
| **`UPSTREAM_SERVER_ERROR`** | `statusCode` in `[500, 502, 503, 504]` | Backoff `FL4` (3 retries), log `UPSTREAM_SERVER_ERROR`, increment `ConsecutiveFailures`. |
| **`UNEXPECTED_HTML`** | `statusCode == 200` missing `normaltable1` and missing Akamai block signatures (e.g., WordPress maintenance/login page) | Quarantine raw payload, log `UNEXPECTED_HTML`, alert Ops (do not count as silent success). |
| **`SCHEMA_DRIFT`** | `normaltable1` present OR missing expected table structure/columns/6 daily headers inside parser (`EMPTY_TABLE` or `< 13` RF / `< 12` WL cells / missing date headers) | Quarantine/preserve raw HTML snapshot, log `SCHEMA_DRIFT` in `Pipeline_Audit_Log`, prevent silent column shift or zero-row false healthy state. |
| **Stateless SNAT & Header Hygiene** | Power Automate `HTTP` actions rotate regional Azure SNAT IPs | **Do not replay cookies** (`Set-Cookie`) across separate `HTTP` actions. Execute **WaterLevel first** -> `rand(4, 9)`s jitter -> **Rainfall**; include `Referer`, desktop `User-Agent`, `Sec-Fetch-*`, `Upgrade-Insecure-Requests: 1`. Preserve no unnecessary authentication. |

---

## 7. Entra ID RBAC & Microsoft Purview Governance (`PROPOSED` / `PENDING APPROVAL`)

### Role-Based Access Control Matrix
| Entra ID Security Group | Membership | Managed Environment (`Prod-BCM-FloodTelemetry`) | `Raw_Telemetry_Snapshots` (Library) | `DropZone_Inbound` (Library) | `Excel_Staging_Workbooks` & SharePoint Lists | Power BI & Copilot Studio |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SG-FloodTel-Admins` | Platform Engineering & BCM Tech Lead (PIM Just-in-Time) | Environment Admin | Full Control (delete blocked by Purview Retention Lock) | Full Control | Full Control | Workspace Admin / Agent Publisher |
| `SG-FloodTel-ServiceAccounts` | Dedicated unattended M365 accounts (`svc-floodtel-rf`, `svc-floodtel-wl`) | Child Flow Embedded `Run only` Connection Owners | **`Contribute-NoDelete`** (Add/Read only; Delete denied) | **Contribute** (Copy to immutable + Delete processed) | Contribute (Lists & Staging Workbooks) | Dataset Query / Build |
| `SG-FloodTel-BCM-Analysts` | Business Continuity & Regional Risk Officers | User (Run Forms / Power Apps) | Read Only | **Contribute** (Drag-and-drop `Ctrl+S` HTML snapshots) | Read on Logs; Contribute on `Alert_Review_Queue` | Viewer + Copilot Chat User |
| `SG-FloodTel-ExecReadOnly` | CRO, Operations Risk Committee, Audit | None | Read Only | Read Only | Read Only | Power BI Viewer / Reader |

### Data Classification & Retention Rules
1. **Raw Public Telemetry (`Raw_Telemetry_Snapshots`):** Sensitivity Label `Public-Verified-External-Source`; Purview Retention Label `BCM-Telemetry-Immutable-1Yr` (**365 days**, cannot be deleted or modified even by Site Collection Admins—preserving forensic evidence for banking BCM post-incident audits).
2. **Operational Drop-Zone (`DropZone_Inbound`):** Sensitivity Label `Public-Verified-External-Source`; **no Purview Retention Lock** so `FL1C_DropZone_AutoIngest` can purge transient uploads immediately after copying byte-exact HTML into `Raw_Telemetry_Snapshots`.
3. **Branch-Mapped Operational Risk (`Alert_Review_Queue`, `Stations_Master` branch links, SharePoint site, Power BI reports):** Sensitivity Label `Internal-Operational-Banking`.
4. **Audit Logging:** Unified Purview Audit Log captures all SharePoint file creations, permission changes, Power Automate runs, and Copilot Studio queries (`180+ days` E3 / `1+ year` E5; exact tenant retention `REQUIRES VALIDATION`).
