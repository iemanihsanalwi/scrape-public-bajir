# PublicInfoBanjir DevTools Network Inspection & HTTP POC Baseline

**Source:** `https://publicinfobanjir.water.gov.my/`  
**Initial DevTools Capture:** `2026-12-12` (UTC)  
**HTTP Connector POC Capture:** `2026-12-13` (UTC / MYT)  
**Evidence Status:** `CONFIRMED` for Johor (`JHR`) single-shot HTTP retrieval; `REQUIRES VALIDATION` for the remaining 15 states/FTs and sustained production scheduling.

---

## 1. Confirmed Data Endpoints & 13 December 2026 HTTP POC Results

### A. Rainfall (Hujan) — `CONFIRMED` (`JHR` POC)
- **Canonical URL:** `GET https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state={STATE_CODE}&district=ALL&station=ALL&loginStatus=0&language=0`
- **Referer:** `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state={STATE_CODE}&type=NEGERI`
- **Observed POC Response (`JHR`):**
  - **HTTP Status:** `200`
  - **Date:** `Sun, 13 Dec 2026 15:23:01 GMT` (`2026-12-13T23:23:01+08:00`)
  - **Content-Type:** `text/html; charset=UTF-8`
  - **Content-Length:** `82,556` bytes uncompressed (note: `~9.4 kB` when gzipped in browser DevTools)
  - **Akamai / Cache Headers:** `X-Akamai-Transformed: 9 9970 0 pmb=mRUM,1`, `Akamai-GRN: 0.2275d117.1797175381.16d4e26`, `Cache-Control: no-store, no-cache, max-age=0`, `Pragma: no-cache`, `Connection: close`, `Set-Cookie`: none emitted.
  - **Telemetry Content:** `<table class='normaltable' id='normaltable1'>` present with **220** numbered station rows (`Bil.` 1..220), 6 rolling daily rainfall headers (`07/12/2026`..`12/12/2026`), `Taburan Hujan dari Tengah Malam (13/12/2026)`, and `Jumlah 1 Jam (Terkini)`. No Akamai blocking page observed.

### B. Water Level (Aras Air) — `CONFIRMED` (`JHR` POC)
- **Canonical URL (direct, avoids 301 from `/index.php/`):** `GET https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state={STATE_CODE}&district=ALL&station=ALL`
- **Referer:** `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state={STATE_CODE}&type=NEGERI`
- **Observed POC Response (`JHR`):**
  - **HTTP Status:** `200`
  - **Date:** `Sun, 13 Dec 2026 15:19:10 GMT` (`2026-12-13T23:19:10+08:00`)
  - **Content-Type:** `text/html; charset=UTF-8`
  - **Content-Length:** `63,205` bytes uncompressed (`~6.6 kB` when gzipped in browser DevTools; WordPress page ID `5342`)
  - **Akamai / Cache Headers:** `X-Akamai-Transformed: 9 6927 0 pmb=mRUM,1`, `Akamai-GRN: 0.2775d117.1797175149.17665426`, `Set-Cookie: qtrans_front_language=my; ...`, `Cache-Control: no-store, no-cache, max-age=0`, `Pragma: no-cache`, `Connection: close`.
  - **Telemetry Content:** `<table class='normaltable-fluid' border='1' id='normaltable1'>` present with **97** numbered `<tr class='item'>` rows (`Bilangan` 1..97), actual water-level measurements, `Normal`/`Alert`/`Warning`/`Danger` thresholds, and station timestamps. No Akamai blocking page observed.

### C. Evidence Scope Classification
- **CONFIRMED (2026-12-13):** Power Automate `HTTP` connector retrieved HTTP `200` genuine `text/html; charset=UTF-8` telemetry containing `id='normaltable1'` for `JHR` Rainfall (`220` rows) and `JHR` Water Level (`97` rows) without Akamai blocking.
- **REQUIRES VALIDATION:** Connectivity across the remaining 15 Malaysian states/Federal Territories, repeated scheduled execution reliability, long-term Akamai WAF tolerance, Power Automate Premium/Process licensing entitlement for unattended execution, production DLP and InfoSec approval, live Excel Online Office Scripts execution against actual POC HTML, end-to-end SharePoint `$batch` ingestion/deduplication, and production throughput.

---

## 2. State Codes (16 States + Federal Territories)

*Source dropdown captured 2026-12-12 (`CONFIRMED` in page markup; HTTP endpoint execution for states other than `JHR` `REQUIRES VALIDATION`):*

| Code | State / Federal Territory | Code | State / Federal Territory |
| :--- | :--- | :--- | :--- |
| `PLS` | Perlis | `MLK` | Melaka |
| `KDH` | Kedah | `JHR` | Johor (`CONFIRMED` POC 2026-12-13) |
| `PNG` | Pulau Pinang | `PHG` | Pahang |
| `PRK` | Perak | `TRG` | Terengganu |
| `SEL` | Selangor | `KEL` | Kelantan |
| `WLH` | Wilayah Persekutuan Kuala Lumpur | `SRK` | Sarawak |
| `PTJ` | Wilayah Persekutuan Putrajaya | `SAB` | Sabah |
| `NSN` | Negeri Sembilan | `WLP` | Wilayah Persekutuan Labuan |

*(Dropdown also lists `ALL` / `Semua`; keep per-state iteration as baseline to stay under M365 payload and timeout limits.)*

---

## 3. Security, WAF & Browser Constraints — `CONFIRMED`

- **CDN / WAF (`CONFIRMED`):** Akamai (`Akamai-GRN`, `X-Akamai-Transformed: ... pmb=mRUM,1`, `Server-Timing: ... ak_p; ...`). Cloud IPs risk `403`/bot challenges without valid `Referer` and browser navigation headers.
- **Cookies & SNAT (`CONFIRMED`):** `aras-air-data` emits `Set-Cookie: qtrans_front_language=my; ... HttpOnly; SameSite=Lax`, whereas `searchresultrainfall.php` emits no `Set-Cookie`. Do not replay cookies across separate Power Automate `HTTP` actions that may rotate Azure SNAT egress IPs.
- **CORS & Framing (`CONFIRMED`):** No `Access-Control-Allow-Origin` header; `X-Frame-Options: SAMEORIGIN,SAMEORIGIN`, `X-Content-Type-Options: nosniff,nosniff`. Direct browser `fetch()` from Excel Online, SharePoint, or Power Apps is blocked (`fetch is not defined` in Office Scripts).
- **Caching (`CONFIRMED`):** `Cache-Control: no-store, no-cache, max-age=0`, `Pragma: no-cache`.

---

## 4. Observed Table Schemas & Parsing Hazards (`CONFIRMED` on 2026-12-13 JHR POC)

### A. Rainfall (`<table class='normaltable' id='normaltable1'>`, 13 Columns)
- **Columns (13):** `Bil.` (`data-th='No'`), `ID Stesen` (`data-th='Station ID'`), `Nama Stesen`, `Daerah`, `Kemaskini Terakhir` (`DD/MM/YYYY HH:mm:ss`), 6 rolling daily totals (`Taburan Hujan Harian`, dynamic `DD/MM/YYYY` headers T-6 to T-1), `Taburan Hujan dari Tengah Malam (DD/MM/YYYY)` (wrapped in `<a href='/index.php/rf-graph/?stationid=...'>`), `Jumlah 1 Jam<br>(Terkini)` (`<td class='info'>value</a></td>` or `<td class='info' id='normal'>1.0</td>`).
- **Confirmed HTML & Data-Quality Hazards (`JHR` 220 rows):**
  1. **Malformed HTML & Scripts:** Response starts with preamble `<link>`, `<script>`, and `<style>` tags (not a root `<!DOCTYPE html>` document), has nested `<tr> <tr>` in `<thead>`, hundreds of orphan `</tr>` tags with no opening `<tr>` before `<td data-th='No'>`, and stray `</a>` tags inside Column 13 (`<td class='info'>0.0</a></td>`) on almost every row (exception observed on row 158 `0360201RF`: `<td class='info' id='normal'>1.0</td>`). Strict XML/XPath parsing fails.
  2. **Duplicate Source `StationID`s Across Distinct Physical Stations (`3 pairs in JHR`):**
     - `1832001`: Row 61 `Felda Air Hitam` (Kluang, graph `1932001`) vs. Row 62 `Empangan Machap` (Kluang, graph `1832001`).
     - `2027001`: Row 25 `Air Hitam Bt. 15` (Muar, graph `25905`) vs. Row 37 `Telok Rimba` (Tangkak, graph `SG MUAR`).
     - `1835001`: Row 60 `Layang-Layang` (Kluang, graph `2230190`) vs. Row 93 `Ladang Pekan` (Kota Tinggi, graph `25925`).
  3. **Leading-Zero & Alphanumeric StationIDs:** Leading-zero numeric strings (`0200012`, `0230996`, `0152637`, `0001234`) and alphanumeric F2 identifiers (`0320091RF`..`0490181RF`) must remain strict text.
  4. **Placeholder `StationID = "No Data"`:** Observed on 4 rows (`28` `Parit Jawa` graph `26047`; `67` `Bt. 21 Kulai` graph `26051`; `72` `Puncak Gunung Pulai` graph `26007`; `80` `Kg. Baru Muafakat` graph `26050`).
  5. **Graph Parameter with Embedded Space:** Row 37 (`2027001` `Telok Rimba`) uses `href='/index.php/rf-graph/?stationid=SG MUAR'` (regex must allow spaces before quote delimiter).
  6. **Partial `-9999.0` Sentinels Mixed with Valid Current Readings:** Observed on 8 stations (`2430002`, `2030071`, `1737001`, `2534160`, `0320091RF`, `0410121RF`, `0360301RF`, `0430011RF`). Example: Row 8 `2430002` (`Empangan Juaseh`) has `-9999.0` for 4 historical days (`T-6`, `T-5`, `T-4`, `T-1`) alongside valid `22.0`, `19.0`, `0.0` midnight, and `0.0` 1-hour. Partial historical failure must NOT mark a valid current reading as offline.
  7. **Midnight vs. 1-Hour Rainfall Distinction:** Row 73 `1534013` (`Kg. Kabong`, Pontian) shows `RainMidnightMm = 65.0` vs. `Rain1HrMm = 0.0`. Parsers and alert rules must keep Columns 12 and 13 strictly distinct.
  8. **Stale Station Timestamps:** Row 181 `0430491RF` (`02:15:00`), Row 158 `0360201RF` (`03:45:00`), and Row 60 `1835001` (`07:45:00`) lag capture time (`23:23 MYT`) by 15.5–21 hours.

### B. Water Level (`<table class='normaltable-fluid' border='1' id='normaltable1'>`, 12 Columns)
- **Columns (12):** `Bilangan` (`data-th='No'`), `ID Stesen` (`data-th='Station ID'`), `Nama Stesen` (`data-th='Station Name'`), `Daerah` (`data-th='District'`), `Lembangan` (`data-th='Main Basin (mm)'`), `Sub Lembangan` (`data-th='Sub River Basin (mm)'`), `Kemaskini Terakhir` (`data-th='Last Update'`, format `DD/MM/YYYY HH:mm`), `Aras Air (m)<br>(Graf)` (`data-th='wl'`, optional `id='alert'|'warning'|'danger'`, multiline `<a href='/index.php/wl-graph/?stationid=...' id='wl|wldanger'>`), `Normal` (`data-th='Normal'`), `Waspada` (`data-th='Alert'`), `Amaran` (`data-th='Warning'`), `Bahaya` (`data-th='Danger'`).
- **Confirmed HTML & Data-Quality Hazards (`JHR` 97 rows):**
  1. **Malformed HTML & Trailing Modal/Scripts:** Response starts with `<style>`, nests `<tr> <tr>` in `<thead>`, emits hundreds of orphan `</tr>` tags in `<tbody>` before `<tr class='item'>`, emits duplicate closing `</table>\r\n </table>`, and appends a Bootstrap `<div id='Modal'>` plus inline jQuery `<script>`. Strict XML/XPath fails.
  2. **Leading-Zero, Alphanumeric & Missing/Placeholder `StationID`s:** Leading zeros (`0200012`, `0230996`, `0152637`, `0001234`), alphanumeric F2 IDs (`0340761WL`..`0430551WL`), `"No Data"` on Row 42 (`Kolam Air di Bt. 21 Kulai`, graph `26051`) and Row 51 (`Sg. Gelang Patah di Kg. Baru Muafakat`, graph `26050`), and **empty string `""`** on Row 60 (`Sg. Kepala Orang di Kg. Sri Jaya`, graph `27226`).
  3. **Graph Key Normalization & Cross-Dataset Linkage:** `stationid` inside `wl-graph` / `rf-graph` `href` links co-located sites (e.g., `2626003_` maps WL `2626401` to RF `2626003`; `SG MUAR` maps WL `2027401` to RF `2027001` `Telok Rimba`). Trailing `_` must be stripped and spaces normalized cleanly without truncating `"SG MUAR"`.
  4. **Negative Measured Water Levels (16 rows):** Legitimate negative MSL/datum readings exist (e.g., `-0.52` on `1829454`, `-0.72` on `1436401`, `-1.27` on `7360911`, `-1.13` on `0460031WL`). Only `-999` / `-9999` sentinels represent null/offline.
  5. **Legitimate Zero-Valued Thresholds:** `Normal = 0.00` occurs on 6 valid stations (`1732405`, `1442402`, `7360911`, `7360922`, `0360301WL`, `0450021WL`), and `Alert = 0.00` with `Normal = -0.30` occurs on Row 53 (`1436401` `Parit Keliling di Kg. Pasir`: `-0.30 < 0.00 < 0.50 < 1.00`). Zero thresholds must NOT be rejected unconditionally.
  6. **Missing Thresholds (`-`) (18 F2 rows):** Rows 71–73, 77, 80–85, 87–88, 90–93, 96–97 contain `-` across all 4 thresholds (`Normal`, `Alert`, `Warning`, `Danger`). Must be classified as `NoThreshold` (never `Normal`, never `0.00`).
  7. **Non-Monotonic Threshold Sequences (2 distinct patterns):**
     - *Normal-only inversion:* Row 1 `2626401` (`Sg. Muar di Kg. Awat`) has `Normal: 18.00 > Alert: 16.92 < Warning: 17.32 < Danger: 17.92`. Critical tiers (`16.92 < 17.32 < 17.92`) remain monotonic; top-down evaluation (`Danger -> Warning -> Alert -> Normal`) remains valid with a `NormalOutOfOrder` anomaly warning.
     - *Critical-tier inversion:* Row 95 `0460031WL` (`Sg. Sedili Kecil di Jamb. Sedili Kecil (F2)`) has `Normal: 0.70, Alert: 2.00, Warning: 1.70, Danger: 2.30` (`Alert > Warning`). Must be flagged `CriticalNonMonotonic`; when measured level is in the inverted breach band (`>= min(Alert, Warning, Danger)`), status must be `ThresholdUncertain` rather than triggering an unjustified operational alert.
  8. **Source CSS Status Attribute Placement:** Observed on Rows 15, 17, 25 as `<td data-th='wl' id='alert'>` while `<a id='wl'>` stays `wl`. Extract status CSS `id` from `<td>` first, falling back to `<a>`.
  9. **Stale Station Timestamps:** Row 86 `0430491WL` reports `13/12/2026 02:15` (~21h stale relative to `23:19 MYT`).
