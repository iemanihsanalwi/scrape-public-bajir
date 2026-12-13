# Testing, POC Regression Fixtures, Audit Verification & Rollout

**Objective:** Validate every parsing hazard observed in the 13 December 2026 Johor HTTP POC and synthetic edge cases, verify banking DLP/RBAC controls via negative testing, and govern the 16-state rollout without falsely claiming production readiness.  
**Honesty Rule:** Only capabilities directly executed and observed (`HTTP-WL-01` and `HTTP-RF-01` on `2026-12-13`) are marked `CONFIRMED`. Parser unit checks and all M365 tenant integration/governance gates remain `PENDING EXECUTION` until run against the target environment.

---

## 1. POC-Grounded & Synthetic HTML Test Fixtures

### Fixture A: Rainfall `JHR` (`fixture-a-rainfall-jhr.html` — Grounded in 2026-12-13 POC Patterns)
Covers verbatim observed patterns from the 2026-12-13 Johor Rainfall payload (`82,556 B`, `220` rows):
- Preamble `<link>`/`<script>`/`<style>` tags before `<table class='normaltable' id='normaltable1'>`, nested `<tr> <tr>` in `<thead>`, `Taburan Hujan dari Tengah Malam (13/12/2026)`, 6 rolling date headers (`07/12/2026`..`12/12/2026`).
- Hundreds of orphan `</tr>` tags with no opening `<tr>` before `<td data-th='No'>` and stray `</a>` in col 13 (`<td class='info'>0.0</a></td>`) plus `<td class='info' id='normal'>1.0</td>`.
- Leading-zero ID (`0200012` `Jeti Kg. Tekam`), alphanumeric F2 ID (`0320091RF` `Ldg. Segamat (F2)`).
- Duplicate source `StationID` collisions separated by distinct graph IDs:
  - `1832001`: `Felda Air Hitam` (`rf-graph/?stationid=1932001`) vs. `Empangan Machap` (`rf-graph/?stationid=1832001`).
  - `2027001`: `Air Hitam Bt. 15` (`rf-graph/?stationid=25905`) vs. `Telok Rimba` (`rf-graph/?stationid=SG MUAR`, space in param).
- Placeholder `"No Data"` `StationID` (`Parit Jawa`, `rf-graph/?stationid=26047`).
- Partial `-9999.0` sentinel mixed with valid readings (`2430002` `Empangan Juaseh`: 4 historical `-9999.0`, midnight `0.0`, 1-hr `0.0`).
- Midnight vs. 1-hr contrast (`1534013` `Kg. Kabong`: midnight `65.0`, 1-hr `0.0`).
- Stale reading (`0430491RF` at `13/12/2026 02:15:00` vs capture `23:23:01+08:00`).
- Unclosed `<td>`, hard-colliding duplicate test pair, and trailing footer `<table>`.

```html
<!-- Preamble mimicking real searchresultrainfall.php -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
<script src="/_abck-telemetry.js"></script>
<style>#normaltable1 td { text-align: center; }</style>
<div class='custyle' style='overflow: auto;'>
  <table class='normaltable' id='normaltable1'>
    <thead>
      <tr>
        <tr>
          <th rowspan='2'>Bil. </th><th rowspan='2'>ID Stesen</th><th rowspan='2'>Nama Stesen</th><th rowspan='2'>Daerah</th>
          <th rowspan='2'>Kemaskini Terakhir</th><th colspan='6'>Taburan Hujan Harian</th>
          <th rowspan='2'>Taburan Hujan dari Tengah Malam (13/12/2026)</th>
          <th rowspan='2'>Jumlah 1 Jam<br>(Terkini)</th>
        </tr>
        <tr>
          <th>07/12/2026</th><th>08/12/2026</th><th>09/12/2026</th><th>10/12/2026</th><th>11/12/2026</th><th>12/12/2026</th>
        </tr>
      </tr>
    </thead>
    <tbody>
      </tr></tr></tr>
      <td data-th='No'>15</td><td data-th='Station ID'>0200012</td><td>Jeti Kg. Tekam</td><td>Segamat</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>17.0</td><td>41.0</td><td>34.0</td><td>5.0</td><td>0.0</td><td><a href='/index.php/rf-graph/?stationid=27251' target='_blank'>4.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>8</td><td data-th='Station ID'>2430002</td><td>Empangan Juaseh</td><td>Segamat</td><td>13/12/2026 22:45:00</td><td>-9999.0</td><td>-9999.0</td><td>-9999.0</td><td>22.0</td><td>19.0</td><td>-9999.0</td><td><a href='/index.php/rf-graph/?stationid=2430002' target='_blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>25</td><td data-th='Station ID'>2027001</td><td>Air Hitam Bt. 15</td><td>Muar</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>0.0</td><td>0.0</td><td>14.0</td><td>0.0</td><td>46.0</td><td><a href='/index.php/rf-graph/?stationid=25905' target='_blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>28</td><td data-th='Station ID'>No Data</td><td>Parit Jawa</td><td>Muar</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>18.0</td><td>1.0</td><td>15.0</td><td>0.0</td><td>16.0</td><td><a href='/index.php/rf-graph/?stationid=26047' target='blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>37</td><td data-th='Station ID'>2027001</td><td>Telok Rimba</td><td>Tangkak</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>6.0</td><td>0.0</td><td>17.0</td><td>22.0</td><td>38.0</td><td><a href='/index.php/rf-graph/?stationid=SG MUAR' target='_blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>61</td><td data-th='Station ID'>1832001</td><td>Felda Air Hitam</td><td>Kluang</td><td>13/12/2026 22:45:00</td><td>18.0</td><td>1.0</td><td>6.0</td><td>25.0</td><td>29.0</td><td>2.0</td><td><a href='/index.php/rf-graph/?stationid=1932001' target='blank'>10.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>62</td><td data-th='Station ID'>1832001</td><td>Empangan Machap</td><td>Kluang</td><td>13/12/2026 22:45:00</td><td>0.0</td><td>0.0</td><td>10.0</td><td>16.0</td><td>28.0</td><td>0.0</td><td><a href='/index.php/rf-graph/?stationid=1832001' target='blank'>0.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>73</td><td data-th='Station ID'>1534013</td><td>Kg. Kabong</td><td>Pontian</td><td>13/12/2026 22:45:00</td><td>4.0</td><td>20.0</td><td>64.0</td><td>4.0</td><td>6.0</td><td>56.0</td><td><a href='/index.php/rf-graph/?stationid=KGKABONG' target='_blank'>65.0</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>119</td><td data-th='Station ID'>0320091RF</td><td>Ldg. Segamat (F2)</td><td>Segamat</td><td>13/12/2026 23:15:00</td><td>0.0</td><td>0.0</td><td>-9999.0</td><td>-9999.0</td><td>-9999.0</td><td>0.5</td><td><a href='/index.php/rf-graph/?stationid=26792' target='_blank'>0.5</a></td><td class='info'>0.0</a></td></tr></tr>
      <td data-th='No'>158</td><td data-th='Station ID'>0360201RF</td><td>Pintu Pasang Surut Kg. Sg. Rengit (F2)</td><td>Batu Pahat</td><td>13/12/2026 03:45:00</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>1.0</td><td><a href='/index.php/rf-graph/?stationid=26868' target='_blank'>3.5</a></td><td class='info' id='normal'>1.0</td></tr>
      <td data-th='No'>221</td><td data-th='Station ID'>9999001</td><td>Synthetic Heavy Unclosed Cell</td><td>Segamat
      <td>13/12/2026 23:15:00</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td>0.0</td><td><a href='/index.php/rf-graph/?stationid=2626003_' target='_blank'>54.0</a></td><td class='info'>38.5</a></td></tr>
    </tbody>
  </table>
</div>
<footer><table id="footer-legend"><tr><td data-th='No'>99</td><td>FOOTER_JUNK</td></tr></table></footer>
```

### Fixture B: Water Level `JHR` (`fixture-b-waterlevel-jhr.html` — Grounded in 2026-12-13 POC Patterns)
Covers verbatim observed patterns from the 2026-12-13 Johor Water Level payload (`63,205 B`, `97` rows):
- `2626401` (`Sg. Muar di Kg. Awat`, `Normal: 18.00 > Alert: 16.92 < Warning: 17.32 < Danger: 17.92`, graph `2626003_`) — note: in real POC `2626401` is `Sg. Muar di Kg. Awat` (whereas `2526411` is `Sg. Muar di Buloh Kasap`).
- `0200012` (leading zero), `0340761WL` (alphanumeric F2), `No Data` (`Kolam Air di Bt. 21 Kulai`, graph `26051`), empty `""` (`Sg. Kepala Orang di Kg. Sri Jaya`, graph `27226`).
- `1436401` (`Parit Keliling di Kg. Pasir`: negative level `-0.72`, `Normal: -0.30`, `Alert: 0.00`, `Warning: 0.50`, `Danger: 1.00`).
- `0460031WL` (`Sg. Sedili Kecil di Jamb. Sedili Kecil (F2)`: negative level `-1.13`, non-monotonic critical `Normal: 0.70, Alert: 2.00, Warning: 1.70, Danger: 2.30`).
- `0330061WL` (`Sg. Sarang Buaya di Bt. 15, Ayer Hitam (F2)`: missing thresholds `-` across all 4 tiers).
- `0152637` (`<td data-th='wl' id='alert'>` CSS status on `<td>` while `<a id='wl'>`).
- `0430491WL` (stale `13/12/2026 02:15` reading), plus synthetic `2430410` (all-`0.00` unconfigured) and `2430409` (`-9999.0` offline), duplicate `</table>\r\n </table>`, and trailing `<div id='Modal'>` + `<script>`.

```html
<style>#normaltable1 td { text-align: center; }</style>
<script src="/_abck-telemetry.js"></script>
<div class='custyle' style='overflow: auto;'>
  <table class='normaltable-fluid' border='1' id='normaltable1'>
    <thead>
      <tr>
        <tr>
          <th rowspan='2'>Bilangan</th><th rowspan='2'>ID Stesen</th><th rowspan='2'>Nama Stesen</th><th rowspan='2'>Daerah</th>
          <th rowspan='2'>Lembangan</th><th rowspan='2'>Sub Lembangan</th><th rowspan='2'>Kemaskini Terakhir</th><th rowspan='2'>Aras Air (m)<br>(Graf)</th>
          <th colspan='4'>Tahap Nilai Ambang</th>
        </tr>
        <tr><th>Normal</th><th id='alert'>Waspada</th><th id='warning'>Amaran</th><th id='danger'>Bahaya</th></tr>
    </thead>
    <tbody>
      </tr></tr></tr>
      <tr class='item'><td data-th='No'>1</td><td data-th='Station ID'>2626401</td><td data-th='Station Name'>Sg. Muar di Kg. Awat</td><td data-th='District'>Segamat</td><td data-th='Main Basin (mm)'>Sungai Muar</td><td data-th='Sub River Basin (mm)'>Sg. Muar</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=2626003_' id='wl' target='blank'>15.18</a></td><td data-th='Normal'>18.00</td><td data-th='Alert'>16.92</td><td data-th='Warning'>17.32</td><td data-th='Danger'>17.92</td></tr>
      <tr class='item'><td data-th='No'>8</td><td data-th='Station ID'>0200012</td><td data-th='Station Name'>Sg. Muar di Jeti Kg. Tekam</td><td data-th='District'>Segamat</td><td data-th='Main Basin (mm)'>Sungai Muar</td><td data-th='Sub River Basin (mm)'>Sg. Muar</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=27251' id='wl' target='_blank'>1.94</a></td><td data-th='Normal'>2.00</td><td data-th='Alert'>2.50</td><td data-th='Warning'>3.50</td><td data-th='Danger'>4.00</td></tr>
      <tr class='item'><td data-th='No'>15</td><td data-th='Station ID'>0152637</td><td data-th='Station Name'>Sg. Sarang Buaya di Kg. Parit Tengah</td><td data-th='District'>Muar</td><td data-th='Main Basin (mm)'>Sungai Sarang Buaya</td><td data-th='Sub River Basin (mm)'>Sg. Sarang Buaya</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl' id='alert'><a href='/index.php/wl-graph/?stationid=26121' id='wl' target='_blank'>2.55</a></td><td data-th='Normal'>0.50</td><td data-th='Alert'>2.00</td><td data-th='Warning'>3.00</td><td data-th='Danger'>4.00</td></tr>
      <tr class='item'><td data-th='No'>53</td><td data-th='Station ID'>1436401</td><td data-th='Station Name'>Parit Keliling di Kg. Pasir</td><td data-th='District'>Johor Bahru</td><td data-th='Main Basin (mm)'>Sungai Skudai</td><td data-th='Sub River Basin (mm)'>Sg. Skudai</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=25929' id='wl' target='blank'>-0.72</a></td><td data-th='Normal'>-0.30</td><td data-th='Alert'>0.00</td><td data-th='Warning'>0.50</td><td data-th='Danger'>1.00</td></tr>
      <tr class='item'><td data-th='No'>60</td><td data-th='Station ID'></td><td data-th='Station Name'>Sg. Kepala Orang di Kg. Sri Jaya</td><td data-th='District'>Kota Tinggi</td><td data-th='Main Basin (mm)'>Sungai Johor</td><td data-th='Sub River Basin (mm)'>Sg. Kepala Orang</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=27226' id='wl' target='blank'>5.92</a></td><td data-th='Normal'>6.00</td><td data-th='Alert'>7.00</td><td data-th='Warning'>7.50</td><td data-th='Danger'>8.00</td></tr>
      <tr class='item'><td data-th='No'>69</td><td data-th='Station ID'>0340761WL</td><td data-th='Station Name'>Sg. Lenik di Kg. Kangkar, Chaah (F2)</td><td data-th='District'>Segamat</td><td data-th='Main Basin (mm)'>Sungai Batu Pahat</td><td data-th='Sub River Basin (mm)'>Sg. Bekok</td><td data-th='Last Update'>13/12/2026 23:00</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26963' id='wl' target='_blank'>8.71</a></td><td data-th='Normal'>11.00</td><td data-th='Alert'>12.60</td><td data-th='Warning'>12.72</td><td data-th='Danger'>13.00</td></tr>
      <tr class='item'><td data-th='No'>71</td><td data-th='Station ID'>0330061WL</td><td data-th='Station Name'>Sg. Sarang Buaya di Bt. 15, Ayer Hitam (F2)</td><td data-th='District'>Muar</td><td data-th='Main Basin (mm)'>Sungai Sarang Buaya</td><td data-th='Sub River Basin (mm)'>Sg. Sarang Buaya</td><td data-th='Last Update'>13/12/2026 23:15</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26867' id='wl' target='_blank'>3.67</a></td><td data-th='Normal'>-</td><td data-th='Alert'>-</td><td data-th='Warning'>-</td><td data-th='Danger'>-</td></tr>
      <tr class='item'><td data-th='No'>86</td><td data-th='Station ID'>0430491WL</td><td data-th='Station Name'>Sg. Siam di Kg. Sg. Siam (F2)</td><td data-th='District'>Kulai</td><td data-th='Main Basin (mm)'>Sungai Johor</td><td data-th='Sub River Basin (mm)'>Sg. Sayong</td><td data-th='Last Update'>13/12/2026 02:15</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26892' id='wl' target='_blank'>18.43</a></td><td data-th='Normal'>18.50</td><td data-th='Alert'>20.10</td><td data-th='Warning'>20.40</td><td data-th='Danger'>20.70</td></tr>
      <tr class='item'><td data-th='No'>95</td><td data-th='Station ID'>0460031WL</td><td data-th='Station Name'>Sg. Sedili Kecil di Jamb. Sedili Kecil (F2)</td><td data-th='District'>Kota Tinggi</td><td data-th='Main Basin (mm)'>Sungai Sedili Kecil</td><td data-th='Sub River Basin (mm)'>Sg. Sedili Kecil</td><td data-th='Last Update'>13/12/2026 22:45</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=26962' id='wl' target='_blank'>-1.13</a></td><td data-th='Normal'>0.70</td><td data-th='Alert'>2.00</td><td data-th='Warning'>1.70</td><td data-th='Danger'>2.30</td></tr>
      <tr class='item'><td data-th='No'>98</td><td data-th='Station ID'>2430410</td><td data-th='Station Name'>Synthetic Unconfigured Zero</td><td data-th='District'>Pontian</td><td data-th='Main Basin (mm)'>Sg. Pontian</td><td data-th='Sub River Basin (mm)'>Sg. Pontian</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430410' id='wl'>2.10</a></td><td data-th='Normal'>0.00</td><td data-th='Alert'>0.00</td><td data-th='Warning'>0.00</td><td data-th='Danger'>0.00</td></tr>
      <tr class='item'><td data-th='No'>99</td><td data-th='Station ID'>2430409</td><td data-th='Station Name'>Synthetic Offline WL</td><td data-th='District'>Kota Tinggi</td><td data-th='Main Basin (mm)'>Sg. Sedili</td><td data-th='Sub River Basin (mm)'>Sg. Sedili</td><td data-th='Last Update'>13/12/2026 22:30</td><td data-th='wl'><a href='/index.php/wl-graph/?stationid=2430409' id='wl'>-9999.0</a></td><td data-th='Normal'>2.00</td><td data-th='Alert'>3.00</td><td data-th='Warning'>3.50</td><td data-th='Danger'>4.00</td></tr>
    </tbody>
  </table>
  </table>
</div>
<div id='Modal' class='modal fade text-center'></div>
<script>$('.modal').on('hidden.bs.modal', function () {});</script>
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

## 2. Complete Regression Testing Matrix (`27` Tests)

| Test ID | Objective | Input Fixture / Environment | Expected Result | Acceptance Criterion | Execution Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **HTTP-WL-01** | Verify Johor Water Level retrieval via Power Automate `HTTP` connector | Live `JHR` `aras-air-data` GET (`2026-12-13 15:19:10 GMT`) | `statusCode: 200`, `63,205 B`, `id='normaltable1'`, `97` rows, no Akamai block | Valid HTML telemetry retrieved cleanly | **`CONFIRMED` (POC 2026-12-13)** |
| **HTTP-RF-01** | Verify Johor Rainfall retrieval via Power Automate `HTTP` connector | Live `JHR` `searchresultrainfall.php` GET (`2026-12-13 15:23:01 GMT`) | `statusCode: 200`, `82,556 B`, `id='normaltable1'`, `220` rows, no Akamai block | Valid HTML telemetry retrieved cleanly | **`CONFIRMED` (POC 2026-12-13)** |
| **ID-01** | Preserve leading-zero `StationID` as text | `0200012`, `0001234`, `0230996`, `0152637` in POC HTML & Excel write | Stored as `"0200012"` (not `200012`); `setNumberFormat("@")` applied before `addRows` | Zero leading-zero loss across Excel/SP/BI/Copilot | `PENDING M365 EXECUTION` |
| **ID-02** | Preserve alphanumeric `StationID` as text | `0340761WL`, `0320091RF` in POC HTML | Stored verbatim without numeric coercion or rejection | Alphanumeric IDs accepted across all layers | `PENDING M365 EXECUTION` |
| **ID-03** | Disambiguate duplicate source `StationID`s | `1832001` (`1932001` vs `1832001`), `2027001` (`25905` vs `SG MUAR`), `1835001` (`2230190` vs `25925`) | `6` distinct `StationKey`s (`CollisionDisambiguatedByGraph`), space in `SG MUAR` -> `SG_MUAR`, `0` merges | Zero silent overwriting or cross-station merging | `PENDING M365 EXECUTION` |
| **ID-04** | Handle empty, `"No Data"`, and hard-colliding IDs | WL Row 60 `""` (`27226`), RF Row 28 `"No Data"` (`26047`), plus synthetic unresolvable pair | `27226`/`26047` -> `MissingSourceId_GraphFallback` (excluded from `FL3` alerts); hard collision -> `Unresolved_Quarantined` | Deterministic handling; unverified IDs cannot trigger branch alerts | `PENDING M365 EXECUTION` |
| **RF-QUALITY-01** | Separate partial `-9999.0` history from valid current reading | RF Row 8 `2430002` (`4x -9999.0` + `0.0` midnight + `0.0` 1-hr) | `isOfflineSensor === false`, `hasPartialSensorFailure === true`, `dataQualityStatus === "PartialHistoricalMissing"`, `rainT6Mm === null`, `rain1HrMm === 0` | Partial sensor failure never masks valid current reading or turns null into zero | `PENDING M365 EXECUTION` |
| **RF-MAPPING-01** | Distinguish midnight accumulation from 1-hour rainfall | RF Row 73 `1534013` (`rainMidnightMm = 65.0`, `rain1HrMm = 0.0`) | `rainMidnightMm === 65`, `rain1HrMm === 0`, `rainfallSeverity === "None"`, `severeRainfallAlerts.length === 0` | Zero false heavy-rain alerts from midnight column | `PENDING M365 EXECUTION` |
| **RF-PARSE-01** | Parse full 13-column rainfall HTML + dynamic 6 dates | Full 220-row JHR POC HTML & Fixture A | `rowsExtracted === 220`, `dailyDatesIso` = `2026-12-07..12`, all 13 cols aligned despite unclosed `<td>` | 100% row & column fidelity | `PENDING M365 EXECUTION` |
| **WL-THRESHOLD-01** | Handle valid `0.00` vs unconfigured `0.00` vs `-` thresholds | `1436401` (`Alert=0.00`, `Normal=-0.30`), `0330061WL` (`-`), `2430410` (`4x 0.00`) | `1436401` -> `thresholdAnomalyFlag === false` (`0.25m` -> `Alert`); `0330061WL` & `2430410` -> `NoThreshold` (`thresholdAnomalyFlag === true`) | Zero thresholds not blindly rejected; `-` never coerced to `0` | `PENDING M365 EXECUTION` |
| **WL-THRESHOLD-02** | Handle `NormalOutOfOrder` vs `CriticalNonMonotonic` | `2626401` (`18.00 > 16.92 < 17.32 < 17.92`) & `0460031WL` (`Alert 2.00 > Warning 1.70`) | `2626401` -> `ValidWithNormalAnomaly` (top-down works); `0460031WL` at `1.85m` -> `ThresholdUncertain` (excluded from auto-alert) | Inverted critical thresholds suppressed from auto-alerting | `PENDING M365 EXECUTION` |
| **WL-QUALITY-01** | Preserve negative water levels & extract `td` CSS status | `1436401` (`-0.72`), `7360911` (`-1.27`), `0152637` (`<td id='alert'>`) | Negative `waterLevelM` preserved; `0152637` `sourceCssStatusId === "alert"` | Negative MSL readings preserved without offline misclassification | `PENDING M365 EXECUTION` |
| **HTML-01** | Survive hundreds of orphan `</tr>` tags & nested `<thead> <tr>` | Full 97-row WL & 220-row RF POC HTML | `rowsExtracted === 97` (WL) and `220` (RF), `rowsRejectedMalformed === 0`, footer tables ignored | Resilient parsing without strict XML/XPath | `PENDING M365 EXECUTION` |
| **HTML-02** | Strip stray `</a>` in col 13 & handle absent `</a>` | RF `<td class='info'>0.0</a></td>` and Row 158 `<td id='normal'>1.0</td>` | Exact numeric extraction (`0` and `1`) without tag bleed | Zero column shifting or NaN failure | `PENDING M365 EXECUTION` |
| **WAF-01** | Detect Akamai blocking page | Fixture C (`Access Denied`, `Reference #`, `_abck`, no `normaltable1`) | `status === "WAF_BLOCKED"`, `rowsExtracted === 0`, archived to `Quarantine/` | WAF block triggers `FL4` & Option C notification | `PENDING M365 EXECUTION` |
| **WAF-02** | Pass valid HTTP 200 containing Akamai scripts | Fixture A / B with `<script src="/_abck-telemetry.js">` + `normaltable1` | `status === "OK"`, normal rows parsed | Zero false-positive quarantine of valid pages | `PENDING M365 EXECUTION` |
| **DEDUP-01** | Idempotent repeated ingestion | Re-run identical Fixture A / B (or JHR POC HTML) twice | Run 2: `rowsInserted === 0`, `rowsDeduplicated === rowsParsed`, prior `IsLatestReading = 1` intact | Retries produce zero duplicate rows | `PENDING M365 EXECUTION` |
| **DEDUP-02** | Distinct stations sharing source ID remain separate on retry | Re-run & update `1832001` (`1932001` vs `1832001`) and `2027001` | Both physical stations retain `IsLatestReading = 1` independently in SharePoint & Power BI | `FL2A`/`FL2B` & `FL3` deactivate/dedup by `StationKey` only | `PENDING M365 EXECUTION` |
| **AUDIT-01** | Preserve raw HTML evidence & row-accounting invariants | Full POC run + malformed/quarantined test | `Raw_Telemetry_Snapshots` stores verbatim HTML; `Pipeline_Audit_Log` records `RowsExtracted === RowsParsed + RowsQuarantined + RowsRejectedMalformed` | 100% row accountability & forensic traceability | `PENDING M365 EXECUTION` |
| **FRESHNESS-01** | Flag stale station readings | RF `0430491RF` (`02:15:00`) / WL `0430491WL` (`02:15`) vs `23:23+08:00` | `isStaleReading === true`, `readingAgeMinutes > 120`, stale count logged | Stale telemetry surfaced in Copilot, Teams, and Power BI | `PENDING M365 EXECUTION` |
| **PERF-01** | Verify 5 MB payload guard (Column-0 slice read only) | Mock workbook throwing if multi-column `getTexts()` called | Both parsers call `table.clearFilters()` + `table.getColumnByName("CompositeKey")` only | Zero multi-column full-table reads | `PENDING M365 EXECUTION` |
| **PRUNE-01** | Verify 48-hour Excel pruning with stale `PartitionDate` | Table containing `IngestDate < cutoff` alongside stale `PartitionDate` | Deletes expired rows via `getEntireRow().delete(up)` + 1-row `deleteRowsAt(0,1)` | Stale stations never block top-row pruning | `PENDING M365 EXECUTION` |
| **SEC-01..05** | Verify DLP static-URI block, `fetch()` block, Purview immutability, Copilot OBO, SharePoint LVT | Target `Prod-BCM-FloodTelemetry` tenant | Unauthorized URLs/scripts/deletes/queries blocked; `PruneBucketKey` & `ReadingTimestampUTC` avoid 5,000 LVT | All 5 security & LVT controls verified | `PENDING M365 VALIDATION` |

---

## 3. Acceptance Criteria (Hard Production Gates)

1. **100% Row Accountability:** Every source row in `normaltable1` is accounted for (`rowsExtracted === rowsParsed + rowsQuarantined + rowsRejectedMalformed`).
2. **Zero Silent Identity Collisions:** Duplicate source `StationID`s (`1832001`, `2027001`, `1835001`) are stored and alerted independently via `CanonicalStationKey`; unresolvable collisions are quarantined with audit reasons.
3. **Zero Rainfall Column Confusion:** Midnight rainfall (`Col 12`) is never mapped into 1-hour rainfall (`Col 13`) or inferred from it.
4. **Zero Parser-Induced False Alerts:** Missing/placeholder IDs (`No Data`, `""`), `CriticalNonMonotonic` uncertain thresholds, and `-9999.0` sentinels never generate automated branch-impact alerts.
5. **Null vs. Zero Integrity:** `-9999.0` and `-` map strictly to `null` (blank in Excel/SharePoint), never `0.00`.
6. **Idempotent Deduplication:** Re-ingesting identical payloads produces `0` inserted rows and preserves active `IsLatestReading = 1` records per `StationKey`.
7. **Traceable Evidence & Auditable Rejections:** Raw HTML snapshots remain immutable in `Raw_Telemetry_Snapshots`, and every rejected/quarantined row carries an explicit `rejectionReason` in `Pipeline_Audit_Log`.

---

## 4. Rollout Waves & Zero-Touch Option C Fallback Runbook

### Phased Rollout (`PENDING APPROVAL` & `REQUIRES VALIDATION`)
- **Wave 1 (`JHR`, `PHG`, `TRG`, `KEL`):** 48-hour continuous soak test -> `>= 99%` `OK` parse rate, `0` silent collisions, `<= 48%` daily `Run script` quota -> **CAB `GATE-05` sign-off required before Wave 2**.
- **Wave 2 (`SEL`, `WLH`, `PTJ`, `NSN`, `MLK`, `PRK`):** Verify 10-state end-to-end cycle `< 12 min` and SharePoint `$batch` `429` rate `< 1%`.
- **Wave 3 (`PLS`, `KDH`, `PNG`, `SRK`, `SAB`, `WLP`):** Full 16-state national coverage; verify `SRK` Column-0 Excel read `< 2.5 MB` and `PruneBucketKey` `<= 2,400` rows/query.

### Zero-Touch Option C Fallback Runbook (No Maker Edits During Incidents)
Because `Prod-BCM-FloodTelemetry` locks human Maker edits and `FL1C_DropZone_AutoIngest` is **always active**:
1. If Akamai trips `CircuitBreakerState = 'Open'`, operators do **not** modify Flow 1 triggers. Flow 1 backs off open states for 2-hour probes via `CircuitBreakerOpenedAtUtc`.
2. BCM Duty Officer opens the state page in a corporate browser (`Ctrl+S` with any filename) and drops the `.html` file into the OneDrive-synced flat **`DropZone_Inbound`** library.
3. **`FL1C_DropZone_AutoIngest`** detects `DatasetType`, resolves `StateCode` via `GraphStationKey` in `Stations_Master`, archives byte-exact HTML into immutable `Raw_Telemetry_Snapshots`, deletes the transient file from `DropZone_Inbound`, and runs `FL2A`/`FL2B` -> `FL3` -> Copilot Studio -> Power BI.
