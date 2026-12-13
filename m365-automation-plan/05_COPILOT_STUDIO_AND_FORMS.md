# Copilot Studio Agent, Microsoft Forms & Analyst Risk Scoring

**Governance Gate:** GATE-04 (AI Governance & Model Risk Sign-Off — `PENDING APPROVAL`)  
**Security Boundary:** Internal SharePoint Lists Only (`https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry`)  
**Specification Status:** `PROPOSED` (updated for `CanonicalStationKey`, `IdentityResolutionStatus`, data-quality flags, and staleness indicators; live Copilot Studio security-trimming test `REQUIRES VALIDATION`).

---

## 1. Copilot Studio Agent: `BCM Flood Risk Advisor`

### Security & Grounding Configuration
| Setting | Required Production Value | Banking Compliance Rationale |
| :--- | :--- | :--- |
| **Authentication** | **Authenticate with Microsoft** (Entra ID OBO) | Enforces Microsoft Graph / SharePoint security trimming; unauthorized users receive zero data. |
| **Access Scope** | Restricted to `SG-FloodTel-BCM-Analysts`, `SG-FloodTel-Admins`, `SG-FloodTel-ExecReadOnly` | Prevents bank-wide exposure of branch operational flood exposure. |
| **General Knowledge (LLM)** | **OFF** | Prevents hallucinated river thresholds, stale training-data flood facts, or ungrounded advice. |
| **Web Search / External Connectors** | **OFF** | Zero direct egress from Copilot Studio to `publicinfobanjir.water.gov.my` or public web. |
| **Grounding Pattern** | **Deterministic Power Automate Agent Flows** with **`Top Count = 5000`** on every SharePoint `Get items` | Prevents SharePoint default `100`-item truncation and 5,000-item LVT errors while supporting multi-state and river-basin queries. |

### System Instructions (Copy-Pasteable)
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

---

## 2. Deterministic Agent Flow Tools (All `Get items` Set `Top Count = 5000`)

| Tool Name | Input Parameters | Indexed SharePoint Query (`Top Count = 5000`) + In-Memory Filter | Returned Fields to Agent |
| :--- | :--- | :--- | :--- |
| `QueryActiveFloodAlerts` | `stateCodesCsv` (optional, default `"ALL"`), `basinKeyword` (optional, default `""`) | 1) `WaterLevel_Readings_Log`: `IsLatestReading eq 1 and (AlertStatus eq 'Danger' or AlertStatus eq 'Warning' or AlertStatus eq 'ThresholdUncertain')` (`Top Count = 5000`)<br>2) `Filter array`: match `stateCodesCsv` (unless `"ALL"`) AND `contains(toLower(coalesce(item()?['MainBasin'],'')), toLower(basinKeyword))`<br>3) When `GraphStationKey` is non-empty, enrich co-located `Rain1HrMm` & `RainMidnightMm` from `Rainfall_Readings_Log` (`StateCode eq '...' and GraphStationKey eq '...' and IsLatestReading eq 1`, `Top Count = 5000`) | `StationKey`, `StationID`, `StationName`, `StateCode`, `District`, `MainBasin`, `IdentityResolutionStatus`, `WaterLevelM`, `DangerM`, `DistanceToDangerM`, `CoLocatedRain1HrMm`, `AlertStatus`, `ThresholdAnomalyFlag`, `ThresholdAnomalyType`, `ThresholdValidationStatus`, `IsStaleReading`, `ReadingAgeMinutes`, `ReadingTimestampISO`, `RawSnapshotPath`, `GraphStationKey` |
| `QueryBranchFloodExposure` | `stateCodesCsv` (optional, default `"ALL"`) | 1) Query active breached `WaterLevel_Readings_Log` (`IsLatestReading eq 1 and (AlertStatus eq 'Danger' or AlertStatus eq 'Warning')`, `Top Count = 5000`)<br>2) Query `Stations_Master` (`BranchCriticality ne 'None'`, `Top Count = 5000`)<br>3) Join in memory strictly on **`StationKey`** (`CanonicalStationKey`, never `StationID`) + query open `Alert_Review_Queue` (`ReviewStatus ne 'Mitigated-Closed'`, `Top Count = 5000`) | `NearbyBranchCode`, `NearbyBranchName`, `BranchCriticality`, `StationKey`, `StationID`, `StationName`, `IdentityResolutionStatus`, `StateCode`, `AlertStatus`, `DistanceToDangerM`, `IsStaleReading`, `ReviewStatus`, `AnalystRiskScore`, `RawSnapshotPath` |
| `QueryHeavyRainfallStations` | `stateCodesCsv` (optional, default `"ALL"`), `districtKeyword` (optional, default `""`) | 1) `Rainfall_Readings_Log`: `IsLatestReading eq 1 and (RainfallSeverity eq 'Heavy' or RainfallSeverity eq 'VeryHeavy')` (`Top Count = 5000`)<br>2) `Filter array`: filter by `stateCodesCsv` and optional `districtKeyword` | `StationKey`, `StationID`, `GraphStationKey`, `IdentityResolutionStatus`, `StateCode`, `StationName`, `District`, `Rain1HrMm`, `RainMidnightMm`, `RainfallSeverity`, `DataQualityStatus`, `HasPartialSensorFailure`, `IsStaleReading`, `ReadingAgeMinutes`, `ReadingTimestampISO`, `RawSnapshotPath` |
| `CheckPipelineHealth` | None | 1) `State_Config`: `Get items` (`Top Count = 5000`) checking any `CircuitBreakerState ne 'Closed'` or stale `LastSuccessUtc`<br>2) `Pipeline_Audit_Log`: `PartitionDate eq '@{variables('varTodayMYT')}'` (`Top Count = 5000`) | `StateCode`, `CircuitBreakerState`, `CircuitBreakerOpenedAtUtc`, `LastSuccessUtc`, `ExecutionStatus`, `RowsExtracted`, `RowsParsed`, `RowsQuarantined`, `RowsRejectedMalformed`, `OfflineSensorCount`, `PartialSensorFailureCount`, `ThresholdAnomalyCount`, `StaleReadingCount`, `ErrorDetail` |

---

## 3. Zero-Copy-Paste Verification: Power Apps Workbench & Pre-Filled Forms

Duty officers never manually type `{CanonicalStationKey}|{TimestampISO}|{Severity}` or leading-zero/alphanumeric IDs (`0200012`, `0340761WL`) during a flood response. Flow 3's Adaptive Card embeds **two zero-typing actions**:

### Primary: Power Apps Canvas Verification Workbench (`?alertItemId=...&stationKey=...`)
- **App Data Sources:** `Alert_Review_Queue`, `Stations_Master` (Standard SharePoint connector, zero extra license).
- **Deep Link Handler (`App.OnStart`):**
  ```powerfx
  Set(varSelectedAlert, LookUp(Alert_Review_Queue, ID = Value(Param("alertItemId"))));
  Set(varSelectedStation, LookUp(Stations_Master, Title = Coalesce(varSelectedAlert.StationKey, Param("stationKey"))));
  ```
- **2-Tap Workflow:** Analyst opens directly to the pre-loaded station card (displaying `StationKey`, verbatim `StationID`, `IdentityResolutionStatus`, and `ThresholdAnomalyType`), picks `ReviewStatus` + `AnalystRiskScore` (`1`–`5`), enters optional notes, and clicks **Submit**.

### Backup: Microsoft Form (`BCM Flood Event Verification & Risk Score`) with Pre-Filled Query Params
Shared internally with `SG-FloodTel-BCM-Analysts` only (Name & email recorded automatically via Entra ID). Flow 3 generates the pre-filled URL using `ENV_FormQ1_AlertKeyId` and `ENV_FormQ2_StationId` so Questions `1` and `2` arrive pre-populated:

| Question # | Field Label | Input Type | Pre-Filled / Options | Maps to `Alert_Review_Queue` Column |
| :--- | :--- | :--- | :--- | :--- |
| `1` | Alert Dedup Key (`Title`) | Short Text | **Pre-filled via URL param** (`{CanonicalStationKey}\|{TimestampISO}\|{Severity}`) | `Title` (lookup key) |
| `2` | Verified Station ID | Short Text | **Pre-filled via URL param** (`0200012`, `0340761WL` preserved as text) | `StationID` |
| `3` | Visual / Ground Verification | Choice | `Confirmed Flooding / Access Blocked`, `Rising Water - Branch Open`, `False Positive / Sensor Anomaly`, `Resolved - Water Receding` | `ReviewStatus` |
| `4` | Composite Operational Risk Score | Rating (`1`–`5`) | `1` (No Impact) to `5` (Evacuate / Failover DR) | `AnalystRiskScore` |
| `5` | Branch & ATM Access Notes | Long Text | Required if score `>= 3` | `AnalystComments` |

### Composite Flood-Risk Scoring Rubric (`1`–`5`)
| Score | Severity Label | Objective Criteria | Mandatory BCM Action |
| :--- | :--- | :--- | :--- |
| **`1`** | Negligible | `Alert` status or `Moderate` rain (`11–29 mm/hr`); no branch road impact | Log in `Alert_Review_Queue`; continue hourly polling |
| **`2`** | Watch | `Warning` level (`DistanceToDangerM > 0.30 m`) or `HeavyRain` (`30–59 mm/hr`) | Notify Branch Manager; verify generator fuel & sandbags |
| **`3`** | Elevated | `Warning` (`<= 0.30 m` to Danger) or `VeryHeavyRain` (`>= 60 mm/hr`); minor road pooling | Activate regional cash-in-transit reroute standby |
| **`4`** | Severe | `Danger` level exceeded (`DistanceToDangerM <= 0`) within 5 km of Tier 2/3 branch | Suspend cash delivery; prepare branch closure notice |
| **`5`** | Critical | `Danger` level exceeded threatening Tier 1 HQ / Data Center / Cash Hub | Trigger BCM Crisis Command & Core Banking DR failover check |

### Intake Flow (`FL_Forms_Alert_Verification`)
1. **Trigger:** `When a new response is submitted` -> `Get response details`.
2. **Role Guard:** Verify `Responder's Email` belongs to `SG-FloodTel-BCM-Analysts` via `Office 365 Groups: Check member groups V2`.
3. **SharePoint Update:** Query `Alert_Review_Queue` (`Title eq '@{outputs('Get_response_details')?['r_AlertKey']}'`, `Top Count = 5000`), update `ReviewStatus`, `AnalystRiskScore`, `AnalystComments`, `ReviewedBy`, `ReviewedAtUtc`.
4. **Teams Thread Update:** Post confirmation reply to BCM Incident channel.
