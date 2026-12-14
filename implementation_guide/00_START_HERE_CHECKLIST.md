# Guide 00: Start Here Checklist and Pre-Flight Access Check

This guide helps you build the PublicInfoBanjir M365 Flood Telemetry Automation solution from scratch using only a web browser on your corporate laptop. You do not need PowerShell, Python, Node, CLI tools, or Tenant/Global Admin access.

---

## 1. Plain-English Overview: How Everything Connects

Every hour (or every 30 minutes during monsoon surges), the system fetches public flood telemetry HTML pages for Malaysia's 16 states and Federal Territories, archives the exact raw HTML file as forensic audit evidence, parses the messy HTML tables inside Excel Online using Office Scripts, stores clean station readings in SharePoint lists, sends flood alerts to Microsoft Teams and Outlook, and feeds live dashboards in Power BI and a Copilot Studio chat advisor.

```text
+------------------------------------------------------------------------------+
| EXTERNAL SOURCE: https://publicinfobanjir.water.gov.my/ (Akamai CDN/WAF)     |
+------------------------------------------------------------------------------+
          |                                           |
   [Option B Primary]                          [Option C Fallback]
   FL1_FloodTelemetry_Ingest_And_Archive       Duty Analyst saves page (Ctrl+S)
   Static-URI Switch (HTTP GET)                into flat DropZone_Inbound library
   WaterLevel -> rand(4,9)s -> Rainfall        FL1C_DropZone_AutoIngest triggers
          |                                           |
          +-------------------+-----------------------+
                              |
                              v
+------------------------------------------------------------------------------+
| Raw_Telemetry_Snapshots (Purview Immutable 1-Yr Retention + Contribute-NoDelete)
| Stores byte-exact HTML files; FL4 logs WAF/HTTP failures & opens circuit     |
+------------------------------------------------------------------------------+
                              |
            +-----------------+-----------------+
            |                                   |
            v                                   v
+-------------------------------+   +-------------------------------+
| FL2A_Parse_And_Upsert_Rainfall|   | FL2B_Parse_And_Upsert_WaterLevel
| Account: svc-floodtel-rf      |   | Account: svc-floodtel-wl      |
| Excel: FloodTelemetry_        |   | Excel: FloodTelemetry_        |
|   Rainfall_Staging.xlsx       |   |   WaterLevel_Staging.xlsx     |
| Script: parseRainfallHtml.ts  |   | Script: parseWaterLevelHtml.ts|
+-------------------------------+   +-------------------------------+
            |                                   |
            +-----------------+-----------------+
                              |
                              v
+------------------------------------------------------------------------------+
| SharePoint Lists (80-op _api/$batch Upsert by StationKey)                    |
| State_Config | Stations_Master | Rainfall_Readings_Log | WaterLevel_Readings |
| Alert_Review_Queue | Pipeline_Audit_Log                                      |
+------------------------------------------------------------------------------+
          |                           |                           |
          v                           v                           v
+-------------------+   +---------------------------+   +----------------------+
| FL3 Alerts (200 OK|   | Analyst Verification      |   | Reporting & AI       |
| Immediate Unblock)|   | Power Apps Workbench      |   | Copilot Studio       |
| Teams Adaptive    |   | Pre-Filled Microsoft Form |   | (BCM Flood Risk      |
| Card + High-Imp   |   | FL_Forms_Alert_           |   |  Advisor, Entra OBO) |
| Outlook Email     |   |   Verification            |   | Power BI Executive   |
+-------------------+   +---------------------------+   +----------------------+
```

> **Watch out:** You do NOT need to wait for IT approval on the Premium `HTTP` connector (`GATE-01` / `GATE-02`) to start building and testing. Build the **Option C** path (`DropZone_Inbound` + `FL1C_DropZone_AutoIngest`) first. It uses 100% Standard M365 connectors and lets you test the entire pipeline on Day 1.

---

## 2. Pre-Flight Corporate Access & Governance Check (Do This FIRST)

Before creating lists or flows, run these quick browser checks on your corporate laptop. If any check fails, copy the matching **IT Ticket / Access Request** template and submit it to your IT / M365 / Power Platform team.

### Check A: SharePoint Site, Lists, Libraries & Purview Retention (`GATE-03`)
1. Open your browser and navigate to `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` (replace `<tenant>` with your bank's M365 tenant prefix).
2. Click the **Settings** gear icon (top-right) -> **Site contents**.
3. Verify you see a **+ New** button with options for **List** and **Document library**.
4. Verify with your M365 Identity/Purview admin that:
   - Entra ID security groups exist: `SG-FloodTel-Admins`, `SG-FloodTel-ServiceAccounts` (containing `svc-floodtel-rf` and `svc-floodtel-wl`), `SG-FloodTel-BCM-Analysts`, `SG-FloodTel-ExecReadOnly`.
   - Custom permission level `Contribute-NoDelete` exists and Purview retention label `BCM-Telemetry-Immutable-1Yr` is published to the site.

- **Copy-Paste IT Ticket (`GATE-03`):**
  > Please provision SharePoint Team Site `https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry` (Private, sensitivity label `Internal-Operational-Banking`) and Entra ID groups `SG-FloodTel-Admins`, `SG-FloodTel-ServiceAccounts` (with service accounts `svc-floodtel-rf` and `svc-floodtel-wl`), `SG-FloodTel-BCM-Analysts`, and `SG-FloodTel-ExecReadOnly` per **GATE-03**. Please also create custom SharePoint permission level `Contribute-NoDelete` and publish Purview retention label `BCM-Telemetry-Immutable-1Yr` for `Raw_Telemetry_Snapshots` only (leave `DropZone_Inbound` without retention lock).
- **Personal Dev Sandbox Workaround:** If you are prototyping in a personal M365 Developer Tenant while waiting for IT, create a standard Private Team Site named `BCM-FloodTelemetry`, use your own account in place of `svc-floodtel-rf` / `svc-floodtel-wl`, and skip the Purview retention label until moving to the corporate tenant.

### Check B: Excel Online `Automate` Tab / Office Scripts
1. In your SharePoint site's **Documents** library (or OneDrive), click **+ New** -> **Excel workbook**.
2. Look at the top ribbon in Excel Online and verify the **Automate** tab is visible.
3. Click **Automate** -> **New Script**. Verify the Code Editor pane opens on the right without a "disabled by administrator" message.

- **Copy-Paste IT Ticket:**
  > Please enable Excel Online Office Scripts (`Automate` tab and Power Automate `Run script` from SharePoint) for `SG-FloodTel-Admins` and `SG-FloodTel-ServiceAccounts` (`svc-floodtel-rf`, `svc-floodtel-wl`) so the flood telemetry parsers can run inside `BCM-FloodTelemetry/Excel_Staging_Workbooks`.
- **Personal Dev Sandbox Workaround:** M365 E3/E5 and Developer Tenants include Office Scripts by default. Verify the **Automate** tab appears in Excel Online.

### Check C: Power Automate Standard Connectors, Solutions & Environment Variables
1. Open `https://make.powerautomate.com` in your browser.
2. In the top-right **Environment** picker, select `Prod-BCM-FloodTelemetry` (or your Dev environment).
3. In the left navigation, click **Solutions** and verify **+ New solution** is enabled.
4. Open a quick test flow and search for these Standard connectors: `SharePoint`, `Excel Online (Business)`, `Microsoft Teams`, `Office 365 Outlook`, and `Microsoft Forms`.

- **Copy-Paste IT Ticket:**
  > Please grant Maker access for `SG-FloodTel-Admins` inside the isolated Managed Environment `Prod-BCM-FloodTelemetry` (or Dev sandbox) with Standard connectors (`SharePoint`, `Excel Online (Business)`, `Microsoft Teams`, `Office 365 Outlook`, `Microsoft Forms`) enabled in the Business DLP group.
- **Personal Dev Sandbox Workaround:** Use your Default or personal Developer environment at `make.powerautomate.com` to build Solution `BCM_FloodTelemetry_Phase1` and export/import it later.

### Check D: Power Automate Premium `HTTP` Connector + DLP Endpoint Filtering (`GATE-01` & `GATE-02`)
**Status:** Required for **Option B (`FL1_FloodTelemetry_Ingest_And_Archive`)**. **NOT required** to build and test **Option C (`DropZone_Inbound` + `FL1C_DropZone_AutoIngest`)**.
1. In `make.powerautomate.com` (inside `Prod-BCM-FloodTelemetry`), create a test Instant flow and add the **HTTP** action (green globe icon, Premium).
2. Try setting its **URI** to `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=JHR&district=ALL&station=ALL` and click **Save**.
3. If Flow Checker shows a DLP violation or asks for a Premium/Process license, Option B is not yet unlocked.

- **Copy-Paste IT Ticket (`GATE-01` & `GATE-02`):**
  > Please approve **GATE-01** (InfoSec external egress for `https://publicinfobanjir.water.gov.my/*` with Option C `DropZone_Inbound` fallback) and **GATE-02** (Power Platform CoE DLP policy on `Prod-BCM-FloodTelemetry` placing the `HTTP` connector in Business with Endpoint Filtering `Allow: https://publicinfobanjir.water.gov.my/*` and `Deny: *`, plus a **Power Automate Process** license for unattended flow `FL1_FloodTelemetry_Ingest_And_Archive`).
- **Personal Dev Sandbox Workaround:** Build `FL1C_DropZone_AutoIngest`, `FL2A`, `FL2B`, `FL3`, `FL4`, and `FL5` immediately using Standard connectors and Option C (`DropZone_Inbound`). If you have a trial Power Automate Premium license in a personal sandbox, you can also build `FL1` right away.

### Check E: Copilot Studio Agent Creation & Entra ID OBO (`GATE-04`)
1. Open `https://copilotstudio.microsoft.com`.
2. Switch to your target environment (`Prod-BCM-FloodTelemetry`) in the top-right picker.
3. Verify you can click **Agents** -> **+ New agent** (or **Create**) and that **Settings -> Security -> Authentication** shows **Authenticate with Microsoft**.

- **Copy-Paste IT Ticket (`GATE-04`):**
  > Please enable Copilot Studio capacity and Maker access for `SG-FloodTel-Admins` in `Prod-BCM-FloodTelemetry` to deploy `BCM Flood Risk Advisor` using **Authenticate with Microsoft** (Entra ID OBO), restricted to `SG-FloodTel-BCM-Analysts`, `SG-FloodTel-Admins`, and `SG-FloodTel-ExecReadOnly`, with General Knowledge OFF and Web Search OFF per **GATE-04**.
- **Personal Dev Sandbox Workaround:** You can start a free Copilot Studio trial in a personal Dev environment to build and test the 4 Agent Flow tools (`QueryActiveFloodAlerts`, `QueryBranchFloodExposure`, `QueryHeavyRainfallStations`, `CheckPipelineHealth`) in the Test Pane.

### Check F: Power BI Workspace, `OData.Feed` & Incremental Refresh (`GATE-05`)
1. Open `https://app.powerbi.com`.
2. Click **Workspaces** in the left rail and check whether `BCM Flood Risk Analytics` exists (or whether you can click **+ New workspace**).
3. Verify you have **Power BI Pro** or **Power BI Premium Per User (PPU)** assigned (click your profile picture top-right -> check license badge) and Power BI Desktop installed on your laptop (or available via corporate Software Center).

- **Copy-Paste IT Ticket (`GATE-05`):**
  > Please create Power BI workspace `BCM Flood Risk Analytics` (with sensitivity label `Internal-Operational-Banking`), assign `SG-FloodTel-Admins` as Admin, `SG-FloodTel-BCM-Analysts` as Contributor/Viewer, and `SG-FloodTel-ExecReadOnly` as Viewer via App, and confirm Power BI Pro/PPU licensing for scheduled `OData.Feed` Incremental Refresh.
- **Personal Dev Sandbox Workaround:** You can build and refresh the entire `.pbix` semantic model locally in Power BI Desktop against your SharePoint lists before publishing to the workspace.

---

## 3. Master Implementation Tracker

Work through these 8 guides in exact order. Keep this checklist open in a browser tab or editor as you build.

| Done | Step | Guide File | Estimated Time | Key Output |
| :--- | :--- | :--- | :--- | :--- |
| [ ] | **0** | [00_START_HERE_CHECKLIST.md](./00_START_HERE_CHECKLIST.md) | 20 min | Corporate access verified; IT tickets submitted for `GATE-01`..`GATE-05` |
| [ ] | **1** | [01_SHAREPOINT_BROWSER_SETUP.md](./01_SHAREPOINT_BROWSER_SETUP.md) | 90–120 min | 3 Document Libraries, 6 SharePoint Lists (`<= 17` indexed cols), 16 `State_Config` rows, `Contribute-NoDelete` + Purview |
| [ ] | **2** | [02_EXCEL_AND_OFFICE_SCRIPTS_SETUP.md](./02_EXCEL_AND_OFFICE_SCRIPTS_SETUP.md) | 45 min | 2 Staging Workbooks (`tblRainfallReadings`, `tblWaterLevelReadings`), 3 Office Scripts tested with Fixtures A & B |
| [ ] | **3** | [03_POWER_AUTOMATE_INGEST_AND_PARSE_FLOWS.md](./03_POWER_AUTOMATE_INGEST_AND_PARSE_FLOWS.md) | 120–150 min | Solution `BCM_FloodTelemetry_Phase1`, 7 Connection References, 6 Environment Variables, `FL1C`, `FL2A`, `FL2B`, `FL1` |
| [ ] | **4** | [04_POWER_AUTOMATE_ALERT_WAF_AND_PRUNE_FLOWS.md](./04_POWER_AUTOMATE_ALERT_WAF_AND_PRUNE_FLOWS.md) | 90–120 min | `FL3` (200 OK non-blocking alerts), `FL4` (7-class WAF retry & circuit breaker), `FL5` (12h prune, kept OFF until smoke test passes) |
| [ ] | **5** | [05_COPILOT_STUDIO_FORMS_AND_POWER_APPS.md](./05_COPILOT_STUDIO_FORMS_AND_POWER_APPS.md) | 90 min | Pre-filled Microsoft Form + `FL_Forms_Alert_Verification`, Power Apps Workbench, Copilot Studio `BCM Flood Risk Advisor` (4 tools) |
| [ ] | **6** | [06_POWER_BI_SEMANTIC_MODEL_SETUP.md](./06_POWER_BI_SEMANTIC_MODEL_SETUP.md) | 60–90 min | `FloodTelemetry_Executive` star-schema, `OData.Feed` Incremental Refresh, 14 DAX measures, RLS, sensitivity label |
| [ ] | **7** | [07_END_TO_END_SMOKE_TEST_AND_TROUBLESHOOTING.md](./07_END_TO_END_SMOKE_TEST_AND_TROUBLESHOOTING.md) | 60 min | 1-state `JHR` Option C + Option B smoke test, idempotency check, Teams/Form/Copilot test, Troubleshooting Cheat Sheet |
