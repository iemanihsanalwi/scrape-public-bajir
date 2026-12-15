# Step 4: 5-Step Smoke Test & Quick Fixes

Verify the single flow and both Excel tables on Johor (`JHR`) first, confirm duplicate prevention works, then enable all 16 states.

---

## 1. 5-Step Smoke Test

1. **Run the flow for `["JHR"]` only:**
   - Close both Excel Online browser tabs (`WaterLevel_Data.xlsx` and `Rainfall_Data.xlsx`).
   - Confirm `StateCodes` in Power Automate is set to `["JHR"]`.
   - Click **Test** -> **Manually** -> **Test** -> **Run flow**.
   - Wait ~15–25 seconds and check that every step inside `Apply to each` shows a green checkmark.

2. **Check `WaterLevel_Data.xlsx` (`tblWaterLevel`):**
   - Open `WaterLevel_Data.xlsx` in Excel Online.
   - Confirm `JHR` station rows appeared (baseline ~97 rows).
   - Spot-check: leading-zero IDs (such as `0200012`) and alphanumeric IDs (`0340761WL`) stay intact as text, negative water levels (such as `-0.52`) are preserved, and missing `-` thresholds appear blank (not `0`) with `Status` = `NoThreshold`.
   - **Close the browser tab.**

3. **Check `Rainfall_Data.xlsx` (`tblRainfall`):**
   - Open `Rainfall_Data.xlsx` in Excel Online.
   - Confirm `JHR` station rows appeared (baseline ~220 rows).
   - Spot-check: `RainMidnightMm` and `Rain1HrMm` are separate columns, `-9999.0` and `-` appear blank (never `0`), and `StationKey` uses the graph key (for example `RF|JHR|1932001` vs `RF|JHR|1832001`).
   - **Close the browser tab.**

4. **Re-run immediately to confirm deduplication:**
   - Run the flow manually a second time right away (with both Excel tabs closed).
   - Open the run history and expand `Run_parseWaterLevel` and `Run_parseRainfall`.
   - Check the script output message: `inserted` should be `0` (or only a few stations whose timestamp updated since the first run), and `skipped` duplicates should match the unchanged rows.

5. **Expand to all 16 states and leave scheduled:**
   - Edit the flow -> update `StateCodes` **Inputs** to:
     ```json
     ["PLS","KDH","PNG","PRK","SEL","WLH","PTJ","NSN","MLK","JHR","PHG","TRG","KEL","SRK","SAB","WLP"]
     ```
   - Click **Save** -> run one manual **Test** (~3–5 minutes total).
   - Confirm multiple `StateCode` values appear in both workbooks, close both Excel tabs, and verify the flow status on the flow details page is **On** for automatic hourly runs.

> **Watch out:** After weeks of hourly scraping, periodically archive or delete older rows from `tblRainfall` and `tblWaterLevel` so each workbook stays well under Excel Online's 25 MB file size limit.

---

## 2. Quick Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `HTTP 423` ("File is locked for shared use") on `Run script` | Someone left `WaterLevel_Data.xlsx` or `Rainfall_Data.xlsx` open in Excel, or `Concurrency Control` is off | Close all Excel browser/desktop tabs for both files, and verify `Apply to each -> Settings -> Concurrency Control = On` with `Degree of parallelism = 1`. |
| `Run script` fails with 5 MB payload limit error | Script tried to read too much data from Excel at once | Both scripts in [01_TEAMS_EXCEL_AND_SCRIPTS.md](file:///c:/Users/ieman/Desktop/Scraping/Public%20Banjir/implementation_guide/01_TEAMS_EXCEL_AND_SCRIPTS.md) read only the `CompositeKey` column in 15,000-row slices. Confirm you pasted the exact script without `getRangeBetweenHeaderAndTotal().getTexts()` on the whole table. |
| `HTTP 403 Forbidden` or `200` page without `normaltable1` | Akamai WAF throttled requests or `Referer` header is missing/wrong | Confirm `Delay_5s` sits between `HTTP_WaterLevel` and `HTTP_Rainfall`, `Degree of parallelism = 1`, and each `HTTP` action sends its matching `Referer` and browser headers. |
| Leading zeros stripped from `StationID` (`0200012` becomes `200012`) | Column was formatted after `addRows` or edited manually as General | Ensure `setNumberFormat("@")` runs before `table.addRows(-1, chunk)` (already built into both scripts). In Power BI, set `StationID` column type to **Text**. |
| Office Script missing from dropdown in Power Automate | Wrong Excel action selected, or script still sits in personal OneDrive | Use **Excel Online (Business): Run script from SharePoint library** when the `.osts` file is in `Documents/FloodData/`, or **Run script** if you left it in OneDrive. |
| Flow stops partway through 16 states when 1 state fails | Default `Run after` skips conditions if the prior `HTTP` action times out or returns 4xx/5xx | Open **Settings -> Run after** on `Check_WaterLevel_HTML` and `Check_Rainfall_HTML` and check both **Is successful** and **Has failed**. |
