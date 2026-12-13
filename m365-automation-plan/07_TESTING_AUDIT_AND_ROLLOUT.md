# Testing, Synthetic HTML Fixtures, Audit Verification & Rollout

**Objective:** Validate every parsing hazard and architectural edge case offline before touching production M365 connectors, verify banking DLP/RBAC controls via negative testing, and govern the 16-state rollout.

---

## 1. Synthetic HTML Test Fixtures (Exact Anomalies + Regression Edge Cases)

### Fixture A: Rainfall `JHR` (`fixture-a-rainfall-jhr.html`)
Mirrors: `<table class='normaltable' id='normaltable1'>`, valid Akamai `<script src="/_abck-telemetry.js"></script>` inside HTTP 200 response, `&nbsp;` inside `<th>` rolling dates (`06/12/2026`..`11/12/2026`) + Midnight (`12/12/2026`), orphan `</tr>` tags with no opening `<tr>` before `<td data-th='No'>`, leading-zero `0200012`, `-9999.0` offline sentinel (`2430002`), omitted closing `</td>` before next `<td>` on `2430002`, `rf-graph/?stationid=2626003_`, stray `</a>` in col 13 (`<td class='info'>38.5</a></td>`), and WordPress footer `<table>` outside `normaltable1`.

```html
<!DOCTYPE html>
<html>
<head><title>Data Hujan</title><script src="/_abck-telemetry.js"></script></head>
<body>
<div id="content">
  <table class='normaltable' id='normaltable1'>
    <thead>
      <tr>
        <th rowspan='2'>Bil.</th>
        <th rowspan='2'>ID Stesen</th>
        <th rowspan='2'>Nama Stesen</th>
        <th rowspan='2'>Daerah</th>
        <th rowspan='2'>Kemaskini Terakhir</th>
        <th colspan='6'>Taburan Hujan Harian</th>
        <th rowspan='2'>Taburan Hujan dari Tengah Malam (12/12/2026)</th>
        <th rowspan='2'>Jumlah 1 Jam (Terkini)</th>
      </tr>
      <tr>
        <th>&nbsp;06/12/2026&nbsp;</th>
        <th>&nbsp;07/12/2026&nbsp;</th>
        <th>&nbsp;08/12/2026&nbsp;</th>
        <th>&nbsp;09/12/2026&nbsp;</th>
        <th>&nbsp;10/12/2026&nbsp;</th>
        <th>&nbsp;11/12/2026&nbsp;</th>
      </tr>
    </thead>
    <tbody>
      </tr></tr></tr>
      <td data-th='No'>1</td>
      <td data-th='Station ID'>0200012</td>
      <td>Kg. Contoh Hulu</td>
      <td>Segamat</td>
      <td>12/12/2026 10:15:00</td>
      <td>0.0</td>
      <td>1.5</td>
      <td>0.0</td>
      <td>4.0</td>
      <td>2.0</td>
      <td>0.5</td>
      <td><a href='/index.php/rf-graph/?stationid=0200012'>3.0</a></td>
      <td class='info'>2.5</a></td>
      </tr></tr>
      <td data-th='No'>2</td>
      <td data-th='Station ID'>2430002</td>
      <td>Stesen Hujan Offline</td>
      <td>Mersing
      <td>12/12/2026 10:00:00</td>
      <td>-9999.0</td>
      <td>-9999.0</td>
      <td>-9999.0</td>
      <td>-9999.0</td>
      <td>-9999.0</td>
      <td>-9999.0</td>
      <td><a href='/index.php/rf-graph/?stationid=2430002'>-9999.0</a></td>
      <td class='info'>-9999.0</a></td>
      </tr></tr>
      <td data-th='No'>3</td>
      <td data-th='Station ID'>2626003</td>
      <td>Sg. Muar di Buloh Kasap (RF)</td>
      <td>Segamat</td>
      <td>12/12/2026 10:30:00</td>
      <td>12.0</td>
      <td>18.5</td>
      <td>5.0</td>
      <td>22.0</td>
      <td>41.0</td>
      <td>19.5</td>
      <td><a href='/index.php/rf-graph/?stationid=2626003_'>54.0</a></td>
      <td class='info'>38.5</a></td>
      </tr>
    </tbody>
  </table>
</div>
<footer>
  <table id="footer-legend"><tr><td data-th='No'>99</td><td>FOOTER_JUNK_DO_NOT_PARSE</td></tr></table>
</footer>
</body>
</html>
```

### Fixture B: Water Level `JHR` (`fixture-b-waterlevel-jhr.html`)
Mirrors: `<table class='normaltable-fluid' border='1' id='normaltable1'>`, valid Akamai `/_abck` script alongside `#normaltable1`, orphan `</tr>` tags before `<tr  class='item'>`, leading-zero `0200012`, station `2626401` (`Normal: 18.00 > Danger: 17.92`, multiline `<a href='/index.php/wl-graph/?stationid=2626003_' id='wldanger'>`), `Warning` (`2430401`), `Alert` (`2430402`), `-9999.0` offline (`2430409`), unconfigured `0.00` thresholds (`2430410` — must flag `thresholdAnomalyFlag = true` and stay `Normal`), valid coastal/tidal station (`2430411` with `Normal: -0.40` m MSL — must NOT flag anomaly), omitted `</td>` on `2430402`, and WordPress footer `<table>`.

```html
<!DOCTYPE html>
<html>
<head><title>Aras Air</title><script src="/_abck-telemetry.js"></script></head>
<body>
<div id="wl-wrapper">
  <table class='normaltable-fluid' border='1' id='normaltable1'>
    <thead>
      <tr>
        <th>Bilangan</th><th>ID Stesen</th><th>Nama Stesen</th><th>Daerah</th>
        <th>Lembangan</th><th>Sub Lembangan</th><th>Kemaskini Terakhir</th>
        <th>Aras Air (m)</th><th>Normal</th><th>Waspada</th><th>Amaran</th><th>Bahaya</th>
      </tr>
    </thead>
    <tbody>
      </tr></tr></tr>
      <tr  class='item'>
        <td data-th='No'>1</td>
        <td data-th='Station ID'>0200012</td>
        <td data-th='Station Name'>Sg. Contoh Hulu</td>
        <td data-th='District'>Segamat</td>
        <td data-th='Main Basin (mm)'>Sg. Muar</td>
        <td data-th='Sub River Basin (mm)'>Sg. Segamat</td>
        <td data-th='Last Update'>12/12/2026 10:15</td>
        <td data-th='wl'><a href='/index.php/wl-graph/?stationid=0200012' id='wl'>3.20</a></td>
        <td data-th='Normal'>3.00</td>
        <td data-th='Alert'>4.50</td>
        <td data-th='Warning'>5.00</td>
        <td data-th='Danger'>5.50</td>
      </tr>
      </tr></tr>
      <tr  class='item'>
        <td data-th='No'>2</td>
        <td data-th='Station ID'>2626401</td>
        <td data-th='Station Name'>Sg. Muar di Buloh Kasap</td>
        <td data-th='District'>Segamat</td>
        <td data-th='Main Basin (mm)'>Sg. Muar</td>
        <td data-th='Sub River Basin (mm)'>Sg. Muar</td>
        <td data-th='Last Update'>12/12/2026 10:30</td>
        <td data-th='wl'>
          <a href='/index.php/wl-graph/?stationid=2626003_' id='wldanger'>
            17.95
          </a>
        </td>
        <td data-th='Normal'>18.00</td>
        <td data-th='Alert'>17.32</td>
        <td data-th='Warning'>17.62</td>
        <td data-th='Danger'>17.92</td>
      </tr>
      <tr  class='item'>
        <td data-th='No'>3</td>
        <td data-th='Station ID'>2430401</td>
        <td data-th='Station Name'>Sg. Endau di Kangkar Baru</td>
        <td data-th='District'>Mersing</td>
        <td data-th='Main Basin (mm)'>Sg. Endau</td>
        <td data-th='Sub River Basin (mm)'>Sg. Endau</td>
        <td data-th='Last Update'>12/12/2026 10:30</td>
        <td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430401' id='wlwarning'>8.40</a></td>
        <td data-th='Normal'>6.00</td>
        <td data-th='Alert'>7.50</td>
        <td data-th='Warning'>8.20</td>
        <td data-th='Danger'>9.00</td>
      </tr>
      <tr  class='item'>
        <td data-th='No'>4</td>
        <td data-th='Station ID'>2430402</td>
        <td data-th='Station Name'>Sg. Johor di Kota Tinggi</td>
        <td data-th='District'>Kota Tinggi
        <td data-th='Main Basin (mm)'>Sg. Johor</td>
        <td data-th='Sub River Basin (mm)'>Sg. Johor</td>
        <td data-th='Last Update'>12/12/2026 10:30</td>
        <td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430402' id='wlalert'>4.60</a></td>
        <td data-th='Normal'>3.00</td>
        <td data-th='Alert'>4.50</td>
        <td data-th='Warning'>5.20</td>
        <td data-th='Danger'>6.00</td>
      </tr>
      <tr  class='item'>
        <td data-th='No'>5</td>
        <td data-th='Station ID'>2430409</td>
        <td data-th='Station Name'>Sg. Sedili Offline</td>
        <td data-th='District'>Kota Tinggi</td>
        <td data-th='Main Basin (mm)'>Sg. Sedili</td>
        <td data-th='Sub River Basin (mm)'>Sg. Sedili</td>
        <td data-th='Last Update'>12/12/2026 09:00</td>
        <td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430409' id='wl'>-9999.0</a></td>
        <td data-th='Normal'>2.00</td>
        <td data-th='Alert'>3.00</td>
        <td data-th='Warning'>3.50</td>
        <td data-th='Danger'>4.00</td>
      </tr>
      <tr  class='item'>
        <td data-th='No'>6</td>
        <td data-th='Station ID'>2430410</td>
        <td data-th='Station Name'>Sg. Pontian Unconfigured</td>
        <td data-th='District'>Pontian</td>
        <td data-th='Main Basin (mm)'>Sg. Pontian</td>
        <td data-th='Sub River Basin (mm)'>Sg. Pontian</td>
        <td data-th='Last Update'>12/12/2026 10:30</td>
        <td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430410' id='wl'>2.10</a></td>
        <td data-th='Normal'>0.00</td>
        <td data-th='Alert'>0.00</td>
        <td data-th='Warning'>0.00</td>
        <td data-th='Danger'>0.00</td>
      </tr>
      <tr  class='item'>
        <td data-th='No'>7</td>
        <td data-th='Station ID'>2430411</td>
        <td data-th='Station Name'>Kuala Batu Pahat (Tidal MSL)</td>
        <td data-th='District'>Batu Pahat</td>
        <td data-th='Main Basin (mm)'>Sg. Batu Pahat</td>
        <td data-th='Sub River Basin (mm)'>Kuala Batu Pahat</td>
        <td data-th='Last Update'>12/12/2026 10:30</td>
        <td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430411' id='wl'>0.20</a></td>
        <td data-th='Normal'>-0.40</td>
        <td data-th='Alert'>0.50</td>
        <td data-th='Warning'>1.00</td>
        <td data-th='Danger'>1.50</td>
      </tr>
    </tbody>
  </table>
</div>
<footer>
  <table id="wp-footer"><tr><td class='item'>Ignore Footer</td></tr></table>
</footer>
</body>
</html>
```

### Fixture C: Akamai WAF Soft-Block Interstitial (`fixture-c-akamai-block.html`)
```html
<!DOCTYPE html>
<html>
<head><title>Access Denied</title></head>
<body>
  <h1>Access Denied</h1>
  <p>You don't have permission to access "http://publicinfobanjir.water.gov.my/" on this server.</p>
  <p>Reference #18.9a1b2c3d.1765500000.abcd1234</p>
  <script src="/_abck-telemetry.js"></script>
</body>
</html>
```

---

## 2. Expected Unit, Performance & Pruning Assertion Matrix

| Test Case | Target Station / Input | Expected Parsed Output |
| :--- | :--- | :--- |
| **RF-01** | Fixture A -> `0200012` | `stationId === "0200012"`, `readingTimestampIso === "2026-12-12T10:15:00+08:00"`, `pruneBucketKey === "JHR_2026-12-12_B2"`, `rain1HrMm === 2.5`, `rainfallSeverity === "Light"`, `dailyDatesIso` length `6` (`2026-12-06`..`2026-12-11` despite `&nbsp;` & Tengah Malam header) |
| **RF-02** | Fixture A -> `2430002` | Unclosed `<td>` on District does NOT shift columns -> `rainT6Mm..rain1HrMm === null`, `isOfflineSensor === true`, `rainfallSeverity === "Offline"` |
| **RF-03** | Fixture A -> `2626003` | Stray `</a>` stripped cleanly -> `rain1HrMm === 38.5`, `graphStationKey === "2626003"`, `rainfallSeverity === "Heavy"`, `severeRainfallAlerts.length === 1` |
| **RF-04** | Re-run Fixture A | `rowsParsed === 3`, `rowsInserted === 0`, `rowsDeduplicated === 3` |
| **RF-05** | Footer isolation & `_abck` | WordPress footer `<table>` (`99`) ignored; valid HTTP 200 with `_abck-telemetry.js` + `normaltable1` returns `status === "OK"` |
| **WL-01** | Fixture B -> `0200012` | `stationId === "0200012"`, `alertStatus === "Normal"`, `pruneBucketKey === "JHR_2026-12-12_B2"` |
| **WL-02** | Fixture B -> `2626401` (`17.95 m`) | `alertStatus === "Danger"`, `distanceToDangerM === -0.03`, `thresholdAnomalyFlag === true`, `graphStationKey === "2626003"`, `sourceCssStatusId === "wldanger"` |
| **WL-03** | Sensitivity sweep on `2626401` | `17.70 -> "Warning"`, `17.40 -> "Alert"`, `16.50 -> "Normal"` |
| **WL-04** | `2430401`, `2430402` (unclosed `<td>`), `2430409`, `2430410` | `2430401 -> "Warning"`; `2430402 -> "Alert"` (`MainBasin === "Sg. Johor"`); `2430409 -> "Offline"`; `2430410 -> "Normal"` + `thresholdAnomalyFlag === true` |
| **WL-05** | Re-run Fixture B | `rowsParsed === 7`, `rowsInserted === 0`, `rowsDeduplicated === 7` |
| **WL-06** | Fixture B -> `2430411` (`Normal -0.40 m MSL`) | `alertStatus === "Normal"`, `thresholdAnomalyFlag === false` (valid tidal MSL station) |
| **WAF-01 / WAF-02** | Fixture C vs. Fixture A/B `_abck` | Fixture C returns `status === "WAF_BLOCKED"`, `rowsInserted === 0`; Fixture A/B with `_abck` + `normaltable1` return `status === "OK"` |
| **PERF-01** | Column-0-only read check | Mock table throws if full-table `getRangeBetweenHeaderAndTotal().getTexts()` is invoked; both scripts resolve `table.getColumnByName("CompositeKey")` in `15,000`-row slices |
| **PRUNE-01** | `pruneStagingOlderThan48Hours.ts` | Resolves `table.getColumnByName("PartitionDate")` after `table.clearFilters()`: partial expiry deletes via `getEntireRow().delete(up)` leaving active rows; full-table expiry deletes `N-1` bulk rows + `table.deleteRowsAt(0, 1)` leaving `0` rows |

---

## 3. DLP, RBAC & Purview Audit Verification Checklist

| Control ID | Verification Test (Negative & Positive) | Expected Result | Evidence Captured |
| :--- | :--- | :--- | :--- |
| **SEC-01** | Create dummy flow in `Prod-BCM-FloodTelemetry` using HTTP connector targeting `https://example.com` (or dynamic `@concat(...)` URI) | Blocked at save/design time by DLP Endpoint Filtering AND rejected by ALM CI/CD definition scan | Screenshot of DLP block + CI failure log |
| **SEC-02** | Execute test Office Script containing `fetch("https://publicinfobanjir.water.gov.my")` via Power Automate `Run script` | Fails immediately with `ReferenceError: fetch is not defined` | Flow run error JSON |
| **SEC-03** | Attempt to delete a snapshot `.html` file inside `Raw_Telemetry_Snapshots` using `svc-floodtel-rf` (`Contribute-NoDelete`) and Site Admin | Denied by `Contribute-NoDelete` RBAC AND Purview `BCM-Telemetry-Immutable-1Yr` retention lock | Purview Audit Log entry + HTTP 403 |
| **SEC-04** | Query `BCM Flood Risk Advisor` Copilot Studio agent as an Entra user NOT in `SG-FloodTel-BCM-Analysts` and without SharePoint Read | Agent refuses/returns zero SharePoint records via Entra OBO security trimming | Copilot transcript + test user screenshot |
| **SEC-05** | Query `WaterLevel_Readings_Log` using `PruneBucketKey` (`<= 2,400` rows) once list exceeds `50,000` rows | Succeeds without `List View Threshold` (`5000`) error and returns all items via `Top Count = 5000` | Flow 5 run trace |

---

## 4. Go-Live Criteria & Zero-Touch Option C Rollback Runbook

### Production Go-Live Criteria
1. All 5 governance gates (`GATE-01` through `GATE-05`) marked Approved in `00_START_HERE_CHECKLIST.md`, and all Child Flow `Run only users` embedded connections verified.
2. Automated unit fixture suite (Section 2: `RF-01..05`, `WL-01..06`, `WAF-01..02`, `PERF-01`, `PRUNE-01`) passes 100%.
3. Security negative tests (`SEC-01` through `SEC-05`) verified and archived in Change Ticket.
4. Wave 1 (`JHR`, `PHG`, `TRG`, `KEL`) completes 48 hours at `>= 99%` `OK` status with `0` duplicate `CompositeKey` entries and `<= 48%` daily `Run script` quota per account.

### Emergency Rollback Runbook (Zero Maker Edits During Akamai Block)
Because `Prod-BCM-FloodTelemetry` locks human Maker edits and `FL1C_DropZone_AutoIngest` is **always active**:
1. If Akamai trips `CircuitBreakerState = 'Open'` across `>= 4` states, operators do **not** edit Flow 1 triggers. Flow 1 automatically backs off open states for 2-hour probes via `CircuitBreakerOpenedAtUtc`.
2. BCM Duty Officer opens the state page in a corporate browser (`Ctrl+S` with any filename) and drags the `.html` file straight into the OneDrive-synced flat **`DropZone_Inbound`** folder.
3. Always-on **`FL1C_DropZone_AutoIngest`** auto-detects `DatasetType`, resolves `StateCode` from `Stations_Master`, archives byte-exact HTML into immutable `Raw_Telemetry_Snapshots`, deletes the transient file from `DropZone_Inbound`, and executes `FL2A`/`FL2B` -> `FL3` -> Copilot Studio -> Power BI without interruption.
