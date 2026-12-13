# Architecture, Egress Boundary & DLP Decisions

**Site:** `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry`  
**Power Platform Environment:** `Prod-BCM-FloodTelemetry` (Managed Environment)  
**Compliance Baseline:** Corporate Banking DLP, Entra ID RBAC, Microsoft Purview Audit & Retention

---

## 1. End-to-End Compliant Architecture

External egress is strictly isolated from internal parsing, storage, alerting, and AI grounding. Raw HTML is never parsed in-flight with `xml()`/`xpath()` and never fetched from Office Scripts (`fetch is not defined`). Option C uses a dedicated non-immutable `DropZone_Inbound` library and always-on `FL1C_DropZone_AutoIngest`, avoiding Purview delete locks and avoiding manual trigger changes in the locked Managed Environment.

```mermaid
flowchart TD
    EXT["External Source: publicinfobanjir.water.gov.my behind Akamai WAF"]

    subgraph EGRESS["External Egress Boundary - Select Active Ingestion Path"]
        OPTA["Option A: Power BI Service Web.Contents + PA ExecuteQueries Bridge"]
        OPTB["Option B: PA HTTP Connector + Static-URI DLP Allowlist + Jitter Loop"]
        OPTC["Option C: DropZone_Inbound Library + Always-On FL1C_DropZone_AutoIngest"]
    end

    subgraph M365["Corporate Banking M365 Tenant Boundary - Entra ID RBAC + Purview"]
        SP_RAW["SharePoint Library: Raw_Telemetry_Snapshots (Purview 1-Yr Immutable Lock)"]
        PA_INGEST["Power Automate FL1 & FL4: Ingestion, WAF Gate, Retry, Audit"]
        PA_RF["Power Automate FL2A: Rainfall Parse & SP $batch Upsert (svc-floodtel-rf)"]
        PA_WL["Power Automate FL2B: WaterLevel Parse & SP $batch Upsert (svc-floodtel-wl)"]
        EXCEL_RF["Excel Rainfall Staging + parseRainfallHtml.ts (48h Buffer)"]
        EXCEL_WL["Excel WaterLevel Staging + parseWaterLevelHtml.ts (48h Buffer)"]
        SP_LISTS["SharePoint Lists: State_Config, Stations_Master, Logs, Alert_Review_Queue, Pipeline_Audit_Log"]
        PA_ALERT["Power Automate FL3: Non-Blocking 200 OK Child Flow & Deduplicated Alerts"]
        TEAMS["Teams Adaptive Cards (Deep Links) & Outlook High-Importance Mail"]
        FORMS["Power Apps Workbench & Pre-Filled Forms: Analyst Risk Scoring"]
        COPILOT["Copilot Studio: BCM Flood Risk Advisor (Entra OBO + SharePoint Only)"]
        PBI["Power BI Executive Model: OData Incremental Refresh & Star-Schema DAX"]
    end

    EXT -->|"HTTPS GET + Referer + Sec-Fetch"| OPTA
    EXT -->|"HTTPS GET + Referer + Sec-Fetch"| OPTB
    EXT -->|"Authorized Workstation Ctrl+S / PQ"| OPTC

    OPTA -->|"ExecuteQueries Rows"| PA_INGEST
    OPTB -->|"Raw HTML Snapshot"| PA_INGEST
    OPTC -->|"Auto-Detect Dataset & State"| PA_INGEST

    PA_INGEST -->|"Archive Immutable HTML"| SP_RAW
    PA_INGEST -->|"WAF Blocks & Retries"| SP_LISTS
    PA_INGEST -->|"Run Child Flow (Retry=None)"| PA_RF
    PA_INGEST -->|"Run Child Flow (Retry=None)"| PA_WL

    PA_RF -->|"Run script (max 5MB)"| EXCEL_RF
    EXCEL_RF -->|"Normalized JSON + newRows"| PA_RF
    PA_RF -->|"80-Op $batch Upsert"| SP_LISTS

    PA_WL -->|"Run script (max 5MB)"| EXCEL_WL
    EXCEL_WL -->|"Normalized JSON + newRows"| PA_WL
    PA_WL -->|"80-Op $batch Upsert"| SP_LISTS

    PA_RF -->|"Stringified alertsJson (200 OK Immediate)"| PA_ALERT
    PA_WL -->|"Stringified alertsJson (200 OK Immediate)"| PA_ALERT
    PA_ALERT -->|"Deduplicated Card + Pre-Filled Links"| TEAMS
    PA_ALERT -->|"Open Incident State"| SP_LISTS

    FORMS -->|"Analyst Risk Score & Sign-Off"| SP_LISTS
    SP_LISTS -->|"Indexed Top=5000 Queries"| COPILOT
    SP_LISTS -->|"OData.Feed Incremental Refresh"| PBI
```

---

## 2. External Ingestion Boundary: Options A, B, and C Decision Matrix

| Evaluation Dimension | Option A: Power BI `Web.Contents` + PA Bridge | Option B: Power Automate `HTTP` Connector + DLP Endpoint Filtering | Option C: Dedicated `DropZone_Inbound` + Always-On `FL1C` (Zero-DLP) |
| :--- | :--- | :--- | :--- |
| **Mechanism** | Power BI Service executes hardened Power Query `Web.Contents` (`RelativePath` + `Query` + Anonymous auth) for both Water Level and Rainfall; Power Automate runs `Run a query against a dataset` (`ExecuteQueries`), normalizes bracketed column keys, and calls `FL2A`/`FL2B` SharePoint `$batch` scope. | Power Automate `HTTP` action issues `GET` requests sequentially across 16 states using static-URI `Switch` branches (`WaterLevel` first, jitter delay, then `Rainfall`), archives raw HTML to `Raw_Telemetry_Snapshots`, then invokes parallel `FL2A` & `FL2B` child flows. | Duty analyst drags browser-saved HTML (`Ctrl+S` with any filename) into flat, OneDrive-synced `DropZone_Inbound` (non-immutable). Always-on `FL1C_DropZone_AutoIngest` auto-detects dataset and resolves `StateCode` from `Stations_Master`, archives to `Raw_Telemetry_Snapshots`, deletes from `DropZone_Inbound`, and invokes `FL2A`/`FL2B`. |
| **DLP & InfoSec Friction** | **Low-Medium:** Uses standard/built-in Power BI connector; `HTTP` connector stays **Blocked** in DLP. Requires InfoSec approval of Power BI Service outbound web refresh to `publicinfobanjir.water.gov.my`. | **Medium-High:** Requires moving `HTTP` connector into Business DLP group with Endpoint Filtering (`Allow: https://publicinfobanjir.water.gov.my/*`, `Deny: *`) AND mitigating the static-URI DLP caveat (Section 3). | **Zero:** Uses 100% standard SharePoint + Excel Online connectors. Zero Power Platform DLP changes required and zero Maker RBAC edits during incidents. |
| **Raw HTML Snapshot Archival** | **Partial:** Power Query parses HTML directly in M; does not store verbatim raw HTML bytes unless exported separately. | **Full:** Captures byte-exact raw HTML response (`text/html; charset=UTF-8`) into `Raw_Telemetry_Snapshots` before parsing for full banking audit lineage. | **Full:** Captures exact browser-saved HTML files into immutable `Raw_Telemetry_Snapshots`. |
| **Refresh Cadence** | **Pro:** max **8** scheduled refreshes/day (every 3h). **PPU / Fabric:** max **48** scheduled refreshes/day (every 30m). | **Unrestricted schedule:** 60-min baseline (24/day) or 30-min monsoon surge (48/day); `6–9 min` end-to-end cycle via parallel `FL2A`/`FL2B` + `$batch`. | **Event-driven on upload:** Analyst drop triggers parsing within seconds (baseline 4x/day or hourly during monsoon watch). |
| **Akamai WAF Exposure** | **Medium:** Power BI cloud egress IPs + Anonymous `Web.Contents` with `Referer` and `User-Agent`. | **Medium-High:** Azure Logic Apps/PA shared SNAT egress IPs are scrutinized by Akamai. Mitigated via `Sec-Fetch-*` navigation headers, no cross-IP cookie replay, jitter, and Flow 4 auto-recovering circuit breaker. | **Lowest:** Corporate proxy/egress IP via standard browser session rarely triggers Akamai challenges. |
| **Licensing** | Power BI Pro (8/day) or PPU/Fabric (48/day) + Standard PA. | Power Automate Premium / Process license required for `HTTP` connector. | Standard M365 E3/E5 only. |
| **Recommended Role** | **Recommended Automated Alternative** when InfoSec refuses `HTTP` connector in DLP and PPU/Fabric (48/day) is available. | **Recommended Primary Automated Architecture** when InfoSec approves isolated `Prod-BCM-FloodTelemetry` DLP exception + raw HTML audit trail is mandatory. | **Recommended Day-1 Immediate Start & Always-On Zero-Touch Fallback** during CAB review or Akamai cloud-IP blocking. |

---

## 3. Critical Power Platform DLP Caveat (Option B Governance)

Per Microsoft Learn documentation for **Power Platform Connector Endpoint Filtering**:
1. Endpoint filtering supports `HTTP`, `HTTP with Microsoft Entra ID`, and `HTTP Webhook` with ordered `Allow`/`Deny` rules ending in `*`.
2. **Design-Time Static Evaluation Limitation:** DLP endpoint filtering **only inspects static URLs entered directly in the action designer**. It **does NOT inspect** dynamic expressions (`concat(...)`), workflow variables, `Compose` outputs, or Environment Variables evaluated at runtime.

### Mandatory Banking Mitigations for Option B
1. **Static Literal URIs Only in `HTTP` Actions:** Flow 1 uses a `Switch` on `StateCode` (16 explicit branches for Water Level + 16 for Rainfall) where every `HTTP` action's `URI` field is a **static hardcoded literal**, e.g. `https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=JHR&district=ALL&station=ALL&loginStatus=0&language=0`. Power Platform DLP evaluates and enforces all 32 endpoints deterministically at design time.
2. **DLP Policy Rule Order in `Prod-BCM-FloodTelemetry`:**
   - Rule 1: `Allow` -> `https://publicinfobanjir.water.gov.my/*`
   - Rule 2: `Deny` -> `*`
3. **Locked Maker RBAC:** In Managed Environment `Prod-BCM-FloodTelemetry`, no human business user has Maker rights; only the CI/CD Deployment Service Principal (`SG-FloodTel-Admins` via PR approval) can deploy or edit flows.
4. **Automated ALM Definition Check:** Pre-deployment CI check inspects exported `definition.json` and fails the build if any `Http` action `inputs.uri` contains `@` (dynamic expression) or does not match `^https://publicinfobanjir\.water\.gov\.my/`.

---

## 4. Verified M365 Platform Limits & Mitigations

| Platform Component | Verified Microsoft Learn Limit | Failure Mode if Unmitigated | Architectural Mitigation in This Plan |
| :--- | :--- | :--- | :--- |
| **Office Scripts (`fetch`)** | `fetch()` blocked in Power Automate (`fetch is not defined`); SharePoint scripts block external calls | Runtime exception on first call | Strictly zero `fetch()` in Office Scripts; scripts accept `rawHtml: string` input only. |
| **Office Scripts Payload & Workbook Size** | **5 MB** workbook request/response limit; **~28.6 MB** (`30,000,000` bytes) parameter cap; **25 MB** max `.xlsx` file size | Reading 21 columns × 14 days (~7.3 MB Day 1, ~102 MB Day 14) triggers immediate 5 MB payload crash | **48-hour Excel staging retention** (`pruneStagingOlderThan48Hours.ts` every 12h) + read **ONLY** `CompositeKey` column via `table.getColumnByName("CompositeKey")` in `15,000`-row slices (`~1.7 MB` max). |
| **Office Scripts Timeout & Rate** | **120s** synchronous timeout; **3 calls / 10 seconds**; **1,600 calls / user / day** (resets 00:00 UTC) | Gateway timeout (`>1,000`-row `deleteRowsAt`) or HTTP `429` throttling | Split `FL2A` (`svc-floodtel-rf`) and `FL2B` (`svc-floodtel-wl`) = **3,200 calls/day** combined (`768`/acct at 30m surge); 4s pacing delay; bulk delete via `getEntireRow().delete(up)` + 1-row `deleteRowsAt(0,1)` guard. |
| **Excel Online Connector** | **Up to 6-min** file lock; **no concurrent writes** to same workbook | Lock conflicts & `429` errors | Separate workbooks (`Rainfall` vs `WaterLevel`) accessed by separate flows (`FL2A` `Concurrency=1`, `FL2B` `Concurrency=1`). |
| **SharePoint List Views & Connector** | **5,000-item** List View Threshold (LVT); **20** max indexed columns; **600 actions/min/connection**; default **100-item** `Get items` cap; REST `$batch` **< 2 MB** | 5-action/row loops hit 600 req/min (`~9,000/hr`); `PartitionDate lt` hits LVT at >5,000 rows; default `Top 100` truncates queries | Pre-fetch `Top Count = 5000` + **80-op REST `_api/$batch`** (`~120 calls/hr`); Flow 5 loops 3-day lookback (`D-9..D-7`) × 16 states × 6 four-hour `PruneBucketKey` buckets (`<= 2,400` rows/query). |
| **Child Flow Timeouts** | `Run a Child Flow` synchronous timeout is **120 seconds**; default retry re-triggers blocked flows | Synchronous blocking approval actions inside `FL3` deadlock alerts and stall `FL2A`/`FL2B` | Remove blocking Approval actions; Step 1 of `FL3` is `Respond to a PowerApp or flow` (`200 OK`, `Asynchronous response = Off`); set `Retry Policy = None` on all `Run a Child Flow` actions. |
| **Power BI Scheduled Refresh & Query** | **8/day** (Pro) vs **48/day** (PPU/Fabric); `ExecuteQueries` max **100,000 rows**, **1,000,000 values**, **15 MB**, **120 req/min**; SharePoint `Tables` chokes at ~300k log rows | Stale refresh, dynamic source error, or multi-hour refresh timeout | Option A uses `RelativePath` + `Query` + Anonymous auth; Option B/C Reporting uses `OData.Feed` (`$select`, `$top=5000`) + **Incremental Refresh** on logs. |

---

## 5. Akamai WAF Error-Detection & Resilience Strategy

`00_DEVTOOLS_INSPECTION.md` confirms Akamai CDN/WAF (`akamai-grn`, `x-akamai-transformed`, `go-mpulse.net` RUM), `aras-air-data` emits `Set-Cookie`, and `Cache-Control: no-cache, no-store`. Valid WordPress HTTP `200` pages routinely include `/_abck` Bot Manager and `go-mpulse` scripts alongside `normaltable1`.

| Layer | Detection Rule | Automated Response (Flow 1 & Flow 4) |
| :--- | :--- | :--- |
| **Transport / Status** | HTTP status in `[403, 429, 500, 502, 503, 504]` or connection timeout | Read `Retry-After` / `retry-after` safely with `isInt()` (falling back if HTTP-date); exponential jittered backoff (`15s -> 45s -> 120s`, max 3 retries). |
| **HTTP 200 Soft-Block (Zero False Positives)** | **Gate:** `not(contains(body, 'normaltable1'))`. Only when `normaltable1` is absent, inspect for `Access Denied`, `Reference #`, `_abck`, `Just a moment` (`WAF_BLOCKED`) vs missing markup (`SCHEMA_DRIFT`) | Never quarantine valid HTTP `200` pages containing `_abck` alongside `normaltable1`. Archive actual failures to `Raw_Telemetry_Snapshots/Quarantine/{YYYY-MM-DD}/`. |
| **Stateless SNAT & Header Hygiene** | Power Automate `HTTP` actions rotate regional Azure SNAT IPs; replaying `Set-Cookie` across different egress IPs triggers Akamai IP-mismatch scoring | **Do not replay cookies** across separate `HTTP` actions. Execute **WaterLevel first** -> `rand(4, 9)`s jitter -> **Rainfall**; include `Referer`, desktop `User-Agent`, `Sec-Fetch-Dest: document`, `Sec-Fetch-Mode: navigate`, `Sec-Fetch-Site: same-origin`, `Upgrade-Insecure-Requests: 1`. |
| **Auto-Recovering Circuit Breaker** | Sequential state loop (`Concurrency = 1`) with `rand(4, 9)`s jitter; if `ConsecutiveFailures >= 3` | Set `CircuitBreakerState = 'Open'` and `CircuitBreakerOpenedAtUtc = utcNow()`. Flow 1 automatically probes `HalfOpen` once `CircuitBreakerOpenedAtUtc < addHours(utcNow(), -2)`; dead-letter logs to `Pipeline_Audit_Log` and alerts Ops to drop HTML in `DropZone_Inbound`. |

---

## 6. Entra ID RBAC & Microsoft Purview Governance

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
3. **Branch-Mapped Operational Risk (`Alert_Review_Queue`, `Stations_Master` branch links, SharePoint site, Power BI reports):** Sensitivity Label `Internal-Operational-Banking` (blocks external sharing, enforces encryption, prevents unapproved export to personal devices via Conditional Access).
4. **Audit Logging:** Unified Purview Audit Log captures all SharePoint file creations, permission changes, Power Automate runs, and Copilot Studio queries for 180+ days (E3) / 1+ year (E5).
