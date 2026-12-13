# PublicInfoBanjir DevTools Network Inspection (Complete)

**Source:** `https://publicinfobanjir.water.gov.my/`  
**Captured:** 2026-12-12 (UTC)  

## 1. Verified Data Endpoints

### A. Rainfall (Hujan)
- **Canonical URL:** `GET https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state={STATE_CODE}&district=ALL&station=ALL&loginStatus=0&language=0`
- **Referer:** `https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state={STATE_CODE}&type=NEGERI`
- **Response:** `text/html; charset=UTF-8` (~9.4 kB gzipped for `JHR`)

### B. Water Level (Aras Air)
- **Canonical URL (direct, avoids 301 from `/index.php/`):** `GET https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state={STATE_CODE}&district=ALL&station=ALL`
- **Referer:** `https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state={STATE_CODE}&type=NEGERI`
- **Response:** `text/html; charset=UTF-8` (~6.6 kB gzipped for `JHR`; WordPress page ID `5342`, emits `set-cookie`)

## 2. Verified State Codes (16 States + Federal Territories)

| Code | State / Federal Territory | Code | State / Federal Territory |
| :--- | :--- | :--- | :--- |
| `PLS` | Perlis | `MLK` | Melaka |
| `KDH` | Kedah | `JHR` | Johor |
| `PNG` | Pulau Pinang | `PHG` | Pahang |
| `PRK` | Perak | `TRG` | Terengganu |
| `SEL` | Selangor | `KEL` | Kelantan |
| `WLH` | Wilayah Persekutuan Kuala Lumpur | `SRK` | Sarawak |
| `PTJ` | Wilayah Persekutuan Putrajaya | `SAB` | Sabah |
| `NSN` | Negeri Sembilan | `WLP` | Wilayah Persekutuan Labuan |

*(Dropdown also lists `ALL` / `Semua`; keep per-state iteration as baseline to stay under M365 payload and timeout limits.)*

## 3. Security, WAF & Browser Constraints
- **CDN / WAF:** Akamai (`akamai-grn`, `x-akamai-transformed`, `go-mpulse.net` RUM). Cloud IPs risk 403/bot challenges without valid `Referer` and browser `User-Agent` headers.
- **CORS & Framing:** No `Access-Control-Allow-Origin` header; `X-Frame-Options: SAMEORIGIN`. Direct browser `fetch()` from Excel Online, SharePoint, or Power Apps is blocked.
- **Caching:** `Cache-Control: max-age=0, no-cache, no-store`, `Pragma: no-cache`.

## 4. Verified Table Schemas & Parsing Hazards

### A. Rainfall (`<table class='normaltable' id='normaltable1'>`)
- **Columns (13):** `Bil.` (`data-th='No'`), `ID Stesen` (`data-th='Station ID'`), `Nama Stesen`, `Daerah`, `Kemaskini Terakhir` (`DD/MM/YYYY HH:mm:ss`), 6 rolling daily totals (`Taburan Hujan Harian`, dynamic `DD/MM/YYYY` headers T-6 to T-1), `Taburan Hujan dari Tengah Malam (DD/MM/YYYY)` (wrapped in `<a href='/index.php/rf-graph/?stationid=...'>`), `Jumlah 1 Jam (Terkini)` (`<td class='info'>value</a></td>`).
- **Hazards:** Hundreds of orphan `</tr>` tags with no opening `<tr>` before `<td data-th='No'>`; stray `</a>` in column 13; `-9999.0` sentinel for offline sensors (observed on station `2430002`).

### B. Water Level (`<table class='normaltable-fluid' border='1' id='normaltable1'>`)
- **Columns (12):** `Bilangan` (`data-th='No'`), `ID Stesen` (`data-th='Station ID'`), `Nama Stesen` (`data-th='Station Name'`), `Daerah` (`data-th='District'`), `Lembangan` (`data-th='Main Basin (mm)'`), `Sub Lembangan` (`data-th='Sub River Basin (mm)'`), `Kemaskini Terakhir` (`data-th='Last Update'`, format `DD/MM/YYYY HH:mm`), `Aras Air (m)` (`data-th='wl'`, multiline `<a href='/index.php/wl-graph/?stationid=...' id='wl|wldanger'>`), `Normal` (`data-th='Normal'`), `Waspada` (`data-th='Alert'`), `Amaran` (`data-th='Warning'`), `Bahaya` (`data-th='Danger'`).
- **Hazards:**
  - Hundreds of orphan `</tr>` tags in `<tbody>` before `<tr  class='item'>` (strict XML/XPath fails).
  - Leading zeros in `ID Stesen` (e.g., `0200012`) must stay strings.
  - Upstream threshold anomalies exist (e.g., station `2626401` has `Normal: 18.00` > `Danger: 17.92`); evaluate status strictly top-down (`Danger` -> `Warning` -> `Alert` -> `Normal`).
  - `stationid` slug inside `wl-graph` / `rf-graph` `href` links co-located Water Level and Rainfall stations (e.g., `2626003_` maps WL `2626401` to RF `2626003`).