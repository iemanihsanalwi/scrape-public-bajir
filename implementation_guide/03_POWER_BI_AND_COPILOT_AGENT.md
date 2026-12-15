# Step 3: Power BI Premium & Copilot Studio Agent

Connect Power BI Premium and a Copilot Studio agent directly to `WaterLevel_Data.xlsx` and `Rainfall_Data.xlsx` in SharePoint.

---

## Part 1: Power BI Premium (Quick Connect)

### 1. Connect to Both SharePoint Excel Workbooks (Browser-Only)

1. Open `https://app.powerbi.com` and open your **Power BI Premium** workspace (marked with a diamond icon).
2. Click **+ New item** -> **Dataflow** -> **Add new tables** -> select **SharePoint folder**.
3. Paste your Team's SharePoint **root site URL** (for example, `https://<your-tenant>.sharepoint.com/sites/FloodTelemetry`) -> sign in with **Organizational account** -> click **Next**.
4. Filter the **Folder Path** column so it contains `/FloodData/`.
5. Click **Binary** next to `WaterLevel_Data.xlsx` -> select the table `tblWaterLevel`.
6. Duplicate the query (or repeat **Get data** -> **SharePoint folder**) for `Rainfall_Data.xlsx` -> select `tblRainfall`.
7. In both queries, clean up the column types before saving:
   - Filter `CompositeKey` to exclude blank or `null` rows.
   - Set `CompositeKey`, `StationKey`, `StateCode`, `StationID`, and `Status` to **Text** (keeps leading zeros).
   - Set `LastUpdated` and `ScrapedAtUtc` to **Date/Time/Timezone**.
   - Set numeric readings and thresholds (`WaterLevelM`, `NormalM`, `AlertM`, `WarningM`, `DangerM`, `RainMidnightMm`, `Rain1HrMm`) to **Decimal number**.
8. Click **Save & close** -> refresh the dataflow -> open or create a **Semantic model** in the same workspace and click **Open data model** to add the 4 DAX measures below and build your report.

> **Watch out:** Always paste the SharePoint **root site URL** (`https://<your-tenant>.sharepoint.com/sites/FloodTelemetry`) without `/Shared Documents/FloodData/`. Never connect to a synced `C:\Users\...\OneDrive` local folder path, or cloud refresh will fail.

*(If you have Power BI Desktop installed, you can also use **Get data -> SharePoint folder** with the same root URL, load `tblWaterLevel` and `tblRainfall`, add the DAX measures below, and click **Publish** to your Power BI Premium workspace.)*

### 2. Schedule Automatic Refresh

1. In your Power BI Premium workspace, click `...` next to your Dataflow (or published Semantic model) -> **Settings**.
2. Expand **Data source credentials** -> click **Edit credentials** -> set **Authentication method** to **OAuth2** -> **Privacy level** to **Organizational** -> click **Sign in**. No gateway is required.
3. Expand **Refresh** -> turn **Configure a refresh schedule** to **On**.
4. Set **Refresh frequency** to **Daily** and **Time zone** to `(UTC+08:00) Kuala Lumpur, Singapore`.
5. Click **Add another time** to add hourly slots (for example, `:15` past every hour so Power BI refreshes right after the hourly Power Automate run finishes). Power BI Premium supports up to 48 scheduled refreshes per day.
6. Click **Apply**.

### 3. Essential DAX Measures (Copy-Paste Ready)

#### Measure 1: `Latest Water Level (m)`

```dax
Latest Water Level (m) =
VAR LatestTime = MAX(tblWaterLevel[LastUpdated])
RETURN
    CALCULATE(
        AVERAGE(tblWaterLevel[WaterLevelM]),
        tblWaterLevel[LastUpdated] = LatestTime
    )
```

#### Measure 2: `Active Danger Stations`

```dax
Active Danger Stations =
COUNTROWS(
    FILTER(
        VALUES(tblWaterLevel[StationKey]),
        VAR LatestTime = CALCULATE(MAX(tblWaterLevel[LastUpdated]))
        VAR LatestStatus =
            CALCULATE(
                MAX(tblWaterLevel[Status]),
                tblWaterLevel[LastUpdated] = LatestTime
            )
        RETURN
            LatestStatus = "Danger"
    )
)
```

#### Measure 3: `Latest 1-Hr Rainfall (mm)`

```dax
Latest 1-Hr Rainfall (mm) =
VAR LatestTime = MAX(tblRainfall[LastUpdated])
RETURN
    CALCULATE(
        AVERAGE(tblRainfall[Rain1HrMm]),
        tblRainfall[LastUpdated] = LatestTime
    )
```

#### Measure 4: `Heavy Rain Stations (1Hr >= 30mm)`

```dax
Heavy Rain Stations (1Hr >= 30mm) =
COUNTROWS(
    FILTER(
        VALUES(tblRainfall[StationKey]),
        VAR LatestTime = CALCULATE(MAX(tblRainfall[LastUpdated]))
        VAR Latest1Hr =
            CALCULATE(
                MAX(tblRainfall[Rain1HrMm]),
                tblRainfall[LastUpdated] = LatestTime
            )
        RETURN
            NOT ISBLANK(Latest1Hr) && Latest1Hr >= 30
    )
)
```

---

## Part 2: Copilot Studio Agent (Quick Connect)

### 1. Create an Authenticated Agent

1. Open `https://copilotstudio.microsoft.com`.
2. Click **+ Create** -> **New agent** -> click **Skip to configure**.
3. Name it `Flood Telemetry Assistant` -> click **Create**.
4. Open **Settings** (top-right) -> **Security** -> **Authentication**.
5. Confirm **Authenticate with Microsoft** is selected -> click **Save**. This ensures users can only query SharePoint files they already have permission to read.

### 2. Connect Both SharePoint Excel Files

1. Open the **Knowledge** tab -> click **+ Add knowledge** -> select **SharePoint**.
2. Browse to your `Flood Telemetry` SharePoint site -> **Documents** -> **FloodData**.
3. Select both `WaterLevel_Data.xlsx` and `Rainfall_Data.xlsx` -> click **Add**.

> **Watch out:** Select the specific `.xlsx` files (or the `FloodData` folder) through SharePoint file browsing. Pasting only a root SharePoint site URL does not index `.xlsx` workbooks. For exact live counts and filtering across tables without waiting on search indexing, either turn **Code interpreter** **On** under **Settings -> Generative AI**, or click **Tools -> + Add a tool** and add the built-in **Excel Online (Business): List rows present in a table** action.

### 3. Add System Instructions

Open **Overview** -> **Instructions** -> click **Edit**, paste the text below, and click **Save**:

```text
You are a flood telemetry assistant answering questions from WaterLevel_Data.xlsx (table tblWaterLevel) and Rainfall_Data.xlsx (table tblRainfall).
Rules:
1. Always use the most recent LastUpdated row per station (StationKey) when answering current-status questions.
2. Always cite StationID, StationName, StateCode, and LastUpdated in your answer.
3. Treat blank measurement or threshold cells as unavailable/offline, never as 0.
4. Keep RainMidnightMm (cumulative rainfall since midnight) and Rain1HrMm (latest 1-hour rainfall) strictly separate. Never combine or substitute them.
5. If a requested state or station has no rows in the workbooks, say so clearly instead of guessing.
```

### 4. Test and Publish

Try these 2 prompts in the **Test your agent** pane on the right:

1. `Which stations in JHR are currently at Danger or Warning water level based on their latest LastUpdated timestamp? Show StationID, StationName, WaterLevelM, DangerM, and LastUpdated.`
2. `Show the top 5 stations in JHR by Rain1HrMm from their latest reading, and list RainMidnightMm in a separate column. Ignore blank readings.`

When both answers look accurate, click **Publish** (top-right) -> open **Channels** -> **Microsoft Teams** -> click **Turn on Teams** so your team can chat with the agent inside Teams.
