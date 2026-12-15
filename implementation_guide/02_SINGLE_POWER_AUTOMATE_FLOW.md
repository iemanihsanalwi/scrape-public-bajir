# Step 2: Single Power Automate Flow (`Scrape_PublicInfoBanjir_AllStates`)

Build one scheduled flow in `https://make.powerautomate.com` that loops through all Malaysian states one by one, fetches Water Level and Rainfall HTML, and runs your two SharePoint Office Scripts.

---

## 1. Create the Flow and Schedule Trigger

1. Open `https://make.powerautomate.com`.
2. Click **+ Create** -> **Scheduled cloud flow**.
3. Set **Flow name** to `Scrape_PublicInfoBanjir_AllStates`.
4. Set **Repeat every** to `1` **Hour** -> click **Create**.
5. Click the **Recurrence** trigger -> open **Advanced parameters** -> set **Time zone** to `(UTC+08:00) Kuala Lumpur, Singapore`.

> **Watch out:** You do not need to wait 1 hour to test the flow. After clicking **Save**, click **Test** (top-right) -> **Manually** -> **Test** -> **Run flow** anytime.

---

## 2. Add `Compose` (`StateCodes`)

1. Click **+** below **Recurrence** -> search for **Compose** (connector: **Data Operation**).
2. Click the action title and rename it to `StateCodes`.
3. For your first test, paste this single-state JSON array into **Inputs**:

```json
["JHR"]
```

4. Once your `JHR` test passes, replace **Inputs** with all 16 state and Federal Territory codes:

```json
["PLS","KDH","PNG","PRK","SEL","WLH","PTJ","NSN","MLK","JHR","PHG","TRG","KEL","SRK","SAB","WLP"]
```

### Reference: 16 Malaysian State Codes

| Code | State / Federal Territory | Code | State / Federal Territory |
| :--- | :--- | :--- | :--- |
| `PLS` | Perlis | `MLK` | Melaka |
| `KDH` | Kedah | `JHR` | Johor |
| `PNG` | Pulau Pinang | `PHG` | Pahang |
| `PRK` | Perak | `TRG` | Terengganu |
| `SEL` | Selangor | `KEL` | Kelantan |
| `WLH` | WP Kuala Lumpur | `SRK` | Sarawak |
| `PTJ` | WP Putrajaya | `SAB` | Sabah |
| `NSN` | Negeri Sembilan | `WLP` | WP Labuan |

---

## 3. Add `Apply to each` (Concurrency = 1)

1. Click **+** below `StateCodes` -> search for **Apply to each** (connector: **Control**). Leave its name as `Apply to each`.
2. Click **Select an output from previous steps** -> click the lightning bolt icon -> choose **Outputs** under `StateCodes` (expression: `@{outputs('StateCodes')}`).
3. Open the **Settings** tab of `Apply to each`:
   - Turn **Concurrency Control** to **On**.
   - Set **Degree of parallelism** to `1`.

> **Watch out:** Never leave Concurrency off. By default Power Automate runs 20 loops in parallel, which causes Excel `423 Locked` errors and Akamai `403` blocks. Also, whenever you type an expression in the **fx** box, type only what is inside `@{...}` (for example, `items('Apply_to_each')`) without the `@{` and `}` wrappers.

---

## 4. Add the 5 Actions Inside `Apply to each`

Add these 5 steps in exact order inside the `Apply to each` loop.

### Action 1: `HTTP` (Rename to `HTTP_WaterLevel`)

- **Connector:** `HTTP` | **Action:** `HTTP`
- **Method:** `GET`
- **URI:**

```text
https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/aras-air-data/?state=@{items('Apply_to_each')}&district=ALL&station=ALL
```

- **Headers** (click the **T** icon on Headers to switch to raw JSON view, or enter each row):

```json
{
  "Referer": "https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=@{items('Apply_to_each')}&type=NEGERI",
  "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
  "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
  "Accept-Language": "en-US,en;q=0.9,ms;q=0.8",
  "Sec-Fetch-Dest": "document",
  "Sec-Fetch-Mode": "navigate",
  "Sec-Fetch-Site": "same-origin",
  "Upgrade-Insecure-Requests": "1",
  "Cache-Control": "no-cache"
}
```

- **Authentication:** `None`

### Action 2: `Condition` (Rename to `Check_WaterLevel_HTML`)

- **Connector:** `Control` | **Action:** `Condition`
- Open **Settings** -> **Run after** -> expand `HTTP_WaterLevel` -> check both **Is successful** and **Has failed** (so one state timeout does not stop the remaining states).
- Set logic to **AND** with these 2 rows:
  1. Left: `@{outputs('HTTP_WaterLevel')?['statusCode']}` | Operator: `is equal to` | Right: `200`
  2. Left: `@{string(outputs('HTTP_WaterLevel')?['body'])}` | Operator: `contains` | Right: `normaltable1`
- Inside the **True** branch, add **Excel Online (Business)** -> **Run script from SharePoint library** and rename it to `Run_parseWaterLevel`:
  - **Location:** Your `Flood Telemetry` SharePoint site
  - **Document Library:** `Documents`
  - **File:** `/FloodData/WaterLevel_Data.xlsx`
  - **Script Location:** Your `Flood Telemetry` SharePoint site
  - **Script Document Library:** `Documents`
  - **Script:** `/FloodData/parseWaterLevel.osts`
  - **rawHtml:** `@{string(outputs('HTTP_WaterLevel')?['body'])}`
  - **stateCode:** `@{items('Apply_to_each')}`
- Leave the **False** branch empty.

### Action 3: `Delay` (Rename to `Delay_5s`)

- **Connector:** `Schedule` | **Action:** `Delay`
- **Count:** `5`
- **Unit:** `Second`

This 5-second pause keeps Akamai from throttling requests and keeps Office Scripts under its `3 calls / 10 seconds` burst limit.

### Action 4: `HTTP` (Rename to `HTTP_Rainfall`)

- **Connector:** `HTTP` | **Action:** `HTTP`
- **Method:** `GET`
- **URI:**

```text
https://publicinfobanjir.water.gov.my/wp-content/themes/shapely/agency/searchresultrainfall.php?state=@{items('Apply_to_each')}&district=ALL&station=ALL&loginStatus=0&language=0
```

- **Headers:**

```json
{
  "Referer": "https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=@{items('Apply_to_each')}&type=NEGERI",
  "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
  "Accept": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
  "Accept-Language": "en-US,en;q=0.9,ms;q=0.8",
  "Sec-Fetch-Dest": "document",
  "Sec-Fetch-Mode": "navigate",
  "Sec-Fetch-Site": "same-origin",
  "Upgrade-Insecure-Requests": "1",
  "Cache-Control": "no-cache"
}
```

- **Authentication:** `None`

### Action 5: `Condition` (Rename to `Check_Rainfall_HTML`)

- **Connector:** `Control` | **Action:** `Condition`
- Open **Settings** -> **Run after** -> expand `HTTP_Rainfall` -> check both **Is successful** and **Has failed**.
- Set logic to **AND** with these 2 rows:
  1. Left: `@{outputs('HTTP_Rainfall')?['statusCode']}` | Operator: `is equal to` | Right: `200`
  2. Left: `@{string(outputs('HTTP_Rainfall')?['body'])}` | Operator: `contains` | Right: `normaltable1`
- Inside the **True** branch, add **Excel Online (Business)** -> **Run script from SharePoint library** and rename it to `Run_parseRainfall`:
  - **Location:** Your `Flood Telemetry` SharePoint site
  - **Document Library:** `Documents`
  - **File:** `/FloodData/Rainfall_Data.xlsx`
  - **Script Location:** Your `Flood Telemetry` SharePoint site
  - **Script Document Library:** `Documents`
  - **Script:** `/FloodData/parseRainfall.osts`
  - **rawHtml:** `@{string(outputs('HTTP_Rainfall')?['body'])}`
  - **stateCode:** `@{items('Apply_to_each')}`
- Leave the **False** branch empty.

> **Watch out:** Do not copy cookies between `HTTP_WaterLevel` and `HTTP_Rainfall`. `aras-air-data` emits `Set-Cookie` while `searchresultrainfall.php` does not, and Power Automate rotates outbound Azure IP addresses between actions. If you kept your `.osts` scripts in OneDrive instead of SharePoint, use **Run script** instead of **Run script from SharePoint library**.

---

## 5. Save the Flow

Click **Save** in the top-right corner, then follow [04_TEST_AND_QUICK_FIXES.md](file:///c:/Users/ieman/Desktop/Scraping/Public%20Banjir/implementation_guide/04_TEST_AND_QUICK_FIXES.md) to run your `["JHR"]` smoke test before expanding to all 16 states.
