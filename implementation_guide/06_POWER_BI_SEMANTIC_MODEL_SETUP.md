# Guide 06: Power BI Semantic Model, Incremental Refresh & DAX Setup

In this guide, you will build the `FloodTelemetry_Executive` star-schema semantic model in **Power BI Desktop**, configure `OData.Feed` Incremental Refresh against your indexed `ReadingTimestampUTC` SharePoint column, paste all **14** DAX measures, configure Row-Level Security (RLS), and publish to the **`BCM Flood Risk Analytics`** workspace in **Power BI Service** (`https://app.powerbi.com`).

> **Watch out:** Never use the default `SharePoint.Tables([ApiVersion = 15])` connector for `WaterLevel_Readings_Log` or `Rainfall_Readings_Log`. That connector downloads every column and hits SharePoint throttling as the logs grow toward 300k+ weekly rows. Always use **`OData.Feed`** with `$select`, `$filter` on indexed `ReadingTimestampUTC`, and `$top=5000`.

---

## 1. Create `RangeStart` and `RangeEnd` Parameters

1. Open **Power BI Desktop** -> click **Home** -> **Transform data** (opens Power Query Editor).
2. On the **Home** ribbon -> **Manage Parameters** -> **New Parameter**:
   - **Name:** `RangeStart` *(exact case)*
   - **Type:** `Date/Time`
   - **Current Value:** `2026-12-12 00:00:00` *(or 7 days before today)*
   - Click **OK**.
3. Click **Manage Parameters** -> **New Parameter**:
   - **Name:** `RangeEnd` *(exact case)*
   - **Type:** `Date/Time`
   - **Current Value:** `2026-12-15 00:00:00` *(or tomorrow's date)*
   - Click **OK**.

---

## 2. Connect Fact & Dimension Tables via `OData.Feed`

### Fact 1: `Fact_WaterLevel` (Verbatim Power Query M)
1. In Power Query Editor: **Home** -> **New Source** -> **Blank Query**.
2. Right-click `Query1` -> **Rename** -> **`Fact_WaterLevel`**.
3. Click **Home** -> **Advanced Editor**, replace everything with the exact snippet below (swap `<tenant>` for your M365 tenant prefix), and click **Done**:

```powerquery
// Define RangeStart and RangeEnd (DateTime) Power BI Incremental Refresh parameters
let
    RangeStartUtc = DateTime.ToText(DateTimeZone.RemoveZone(DateTimeZone.From(RangeStart)), "yyyy-MM-ddTHH:mm:ssZ"),
    RangeEndUtc = DateTime.ToText(DateTimeZone.RemoveZone(DateTimeZone.From(RangeEnd)), "yyyy-MM-ddTHH:mm:ssZ"),
    FeedUrl = "https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry/_api/web/lists/getbytitle('WaterLevel_Readings_Log')/items"
        & "?$select=Id,Title,StationKey,StationID,GraphStationKey,IdentityResolutionStatus,StateCode,MainBasin,ReadingTimestampISO,ReadingTimestampUTC,PartitionDate,WaterLevelM,NormalM,AlertM,WarningM,DangerM,AlertStatus,DistanceToDangerM,ThresholdAnomalyFlag,ThresholdAnomalyType,ThresholdValidationStatus,IsOfflineSensor,IsStaleReading,ReadingAgeMinutes,IsLatestReading"
        & "&$filter=ReadingTimestampUTC ge datetime'" & RangeStartUtc & "' and ReadingTimestampUTC lt datetime'" & RangeEndUtc & "'"
        & "&$top=5000",
    Source = OData.Feed(FeedUrl, null, [Implementation = "2.0"]),
    Typed = Table.TransformColumnTypes(Source, {
        {"Title", type text},
        {"StationKey", type text},
        {"StationID", type text},
        {"GraphStationKey", type text},
        {"IdentityResolutionStatus", type text},
        {"StateCode", type text},
        {"ReadingTimestampUTC", type datetime},
        {"WaterLevelM", type number},
        {"DangerM", type number},
        {"DistanceToDangerM", type number},
        {"ThresholdAnomalyFlag", type logical},
        {"ThresholdAnomalyType", type text},
        {"ThresholdValidationStatus", type text},
        {"IsOfflineSensor", type logical},
        {"IsStaleReading", type logical},
        {"ReadingAgeMinutes", Int64.Type},
        {"IsLatestReading", Int64.Type}
    })
in
    Typed
```

4. When Power BI prompts **Edit Credentials**, choose **Organizational account** -> **Sign in** with your corporate M365 account (or service account) -> **Connect**.

> **Watch out (`ReadingTimestampMYT` & `PartitionDate` Type):**
> The `Pipeline Freshness Lag (Min)` DAX measure in `06_POWER_BI_REPORTING.md` references `Fact_WaterLevel[ReadingTimestampMYT]`, and the star schema joins `Dim_Date` on `PartitionDate` (`date` type). Because `ReadingTimestampMYT` is not a raw SharePoint column, add it inside Power Query right after `Typed`:
> - Click **Add Column** -> **Custom Column** -> Name: `ReadingTimestampMYT` -> Formula: `DateTimeZone.RemoveZone(DateTimeZone.SwitchZone(DateTimeZone.From([ReadingTimestampISO]), 8, 0))` -> set Data Type to **Date/Time**.
> - Also change `PartitionDate` Data Type to **Date** (using **Transform -> Data Type -> Date**), and rename `Title` to `CompositeKey` if desired.

### Fact 2: `Fact_Rainfall` (Mirrored `OData.Feed` Query)
Create a second Blank Query named **`Fact_Rainfall`** using the mirrored `OData.Feed` pattern against `Rainfall_Readings_Log`:

```powerquery
let
    RangeStartUtc = DateTime.ToText(DateTimeZone.RemoveZone(DateTimeZone.From(RangeStart)), "yyyy-MM-ddTHH:mm:ssZ"),
    RangeEndUtc = DateTime.ToText(DateTimeZone.RemoveZone(DateTimeZone.From(RangeEnd)), "yyyy-MM-ddTHH:mm:ssZ"),
    FeedUrl = "https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry/_api/web/lists/getbytitle('Rainfall_Readings_Log')/items"
        & "?$select=Id,Title,StationKey,StationID,GraphStationKey,IdentityResolutionStatus,StateCode,ReadingTimestampISO,ReadingTimestampUTC,PartitionDate,Rain1HrMm,RainMidnightMm,RainfallSeverity,DataQualityStatus,HasPartialSensorFailure,HistoricalValidDaysCount,IsOfflineSensor,IsStaleReading,ReadingAgeMinutes,IsLatestReading"
        & "&$filter=ReadingTimestampUTC ge datetime'" & RangeStartUtc & "' and ReadingTimestampUTC lt datetime'" & RangeEndUtc & "'"
        & "&$top=5000",
    Source = OData.Feed(FeedUrl, null, [Implementation = "2.0"]),
    Typed = Table.TransformColumnTypes(Source, {
        {"Title", type text},
        {"StationKey", type text},
        {"StationID", type text},
        {"GraphStationKey", type text},
        {"IdentityResolutionStatus", type text},
        {"StateCode", type text},
        {"ReadingTimestampUTC", type datetime},
        {"PartitionDate", type date},
        {"Rain1HrMm", type number},
        {"RainMidnightMm", type number},
        {"RainfallSeverity", type text},
        {"DataQualityStatus", type text},
        {"HasPartialSensorFailure", type logical},
        {"HistoricalValidDaysCount", Int64.Type},
        {"IsOfflineSensor", type logical},
        {"IsStaleReading", type logical},
        {"ReadingAgeMinutes", Int64.Type},
        {"IsLatestReading", Int64.Type}
    })
in
    Typed
```

### Fact 3 & Dimension Tables
Create the remaining 6 tables via `OData.Feed` (with `$select` & `$top=5000`) or Power Query derived tables:
1. **`Fact_AlertReviews`**: `OData.Feed` on `Alert_Review_Queue` selecting `Id,Title,StationKey,StationID,IdentityResolutionStatus,Severity,ReviewStatus,AnalystRiskScore`. Rename `Title` -> `AlertDedupKey`.
2. **`Dim_State`**: `OData.Feed` on `State_Config` selecting `Title,StateName,RegionGroup,RolloutWave`. Rename `Title` -> `StateCode`.
3. **`Dim_Station`**: `OData.Feed` on `Stations_Master` selecting `Title,StationID,DatasetType,CoLocatedSiteKey,GraphStationKey,IdentityResolutionStatus,StateCode,NearbyBranchCode,NearbyBranchName,BranchCriticality,MainBasin,ThresholdAnomalyFlag,ThresholdAnomalyType`. Rename `Title` -> `StationKey`.
4. **`Dim_CoLocatedSite`**: Reference `Dim_Station` -> filter `CoLocatedSiteKey <> null and CoLocatedSiteKey <> ""` -> select `CoLocatedSiteKey,StateCode,GraphStationKey,District` -> **Remove Duplicates** on `CoLocatedSiteKey`.
5. **`Dim_Branch`**: Reference `Dim_Station` -> filter `NearbyBranchCode <> null and NearbyBranchCode <> ""` -> select `NearbyBranchCode,NearbyBranchName,BranchCriticality` -> merge `Dim_State[RegionGroup]` on `StateCode` -> **Remove Duplicates** on `NearbyBranchCode`.
6. **`Dim_Date`**: Generate a date calendar table in Power Query covering your operational dates (`PartitionDate` PK, `Year`, `Month`, `MonsoonSeason` e.g. `Northeast Monsoon` for Nov–Mar, `Southwest Monsoon` for May–Sep, `Inter-Monsoon` for Apr/Oct).

Click **Home -> Close & Apply**.

---

## 3. Build Star-Schema Relationships (Join Exclusively on `StationKey`)

Open **Model view** (left rail icon) and verify these exact **`1:N` (`One-to-many`, `Single` cross-filter direction)** relationships. Delete any auto-detected relationships on `StationID`!

| From (1 Side — Dimension) | To (Many Side — Fact / Child) | Join Column |
| :--- | :--- | :--- |
| `Dim_State` | `Dim_Station` | `StateCode` -> `StateCode` |
| `Dim_State` | `Fact_WaterLevel` | `StateCode` -> `StateCode` |
| `Dim_State` | `Fact_Rainfall` | `StateCode` -> `StateCode` |
| `Dim_CoLocatedSite` | `Dim_Station` | `CoLocatedSiteKey` -> `CoLocatedSiteKey` |
| `Dim_Branch` | `Dim_Station` | `NearbyBranchCode` -> `NearbyBranchCode` |
| `Dim_Station` | `Fact_WaterLevel` | **`StationKey` -> `StationKey`** |
| `Dim_Station` | `Fact_Rainfall` | **`StationKey` -> `StationKey`** |
| `Dim_Station` | `Fact_AlertReviews` | **`StationKey` -> `StationKey`** |
| `Dim_Date` | `Fact_WaterLevel` | `PartitionDate` -> `PartitionDate` |
| `Dim_Date` | `Fact_Rainfall` | `PartitionDate` -> `PartitionDate` |

> **Watch out:** NEVER join `Fact_WaterLevel`, `Fact_Rainfall`, or `Fact_AlertReviews` to `Dim_Station` on `StationID`. Duplicate `StationID`s (`1832001`, `2027001`, `1835001`) and `"No Data"` rows would trigger many-to-many join errors and double-count flood metrics. Always join on **`StationKey`**.

---

## 4. Enable Incremental Refresh on `Fact_WaterLevel` & `Fact_Rainfall`

1. In **Model view** (or **Data view**), right-click **`Fact_WaterLevel`** -> **Incremental refresh**.
2. Turn **Incremental refresh this table** = **ON**.
3. **Archive data starting:** **`7` `Days`** before refresh date (or `30`–`90` days if you want Power BI to keep history beyond SharePoint's 7-day rolling window).
4. **Incrementally refresh data starting:** **`1` `Days`** before refresh date.
5. Check **Detect data changes** (optional, or leave unchecked for clean 1-day partition refresh) -> click **Apply**.
6. Repeat the exact same steps for **`Fact_Rainfall`**.

---

## 5. Paste All 14 Production DAX Measures

In **Report view**, create a dedicated measures table (**Home -> Enter data** -> name table `_Measures` -> **Load**), or add each measure directly on its fact table via **Table tools -> New measure**. Paste every measure below verbatim from `06_POWER_BI_REPORTING.md`:

```dax
Active Danger Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    Fact_WaterLevel[AlertStatus] = "Danger"
)
```

```dax
Active Warning Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    Fact_WaterLevel[AlertStatus] = "Warning"
)
```

```dax
Active Danger or Warning Basins =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[MainBasin]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    Fact_WaterLevel[AlertStatus] IN {"Danger", "Warning"},
    NOT ISBLANK(Dim_Station[MainBasin])
)
```

```dax
Latest Water Level (m) =
CALCULATE(
    AVERAGE(Fact_WaterLevel[WaterLevelM]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    NOT ISBLANK(Fact_WaterLevel[WaterLevelM])
)
```

```dax
Min Distance to Danger (m) =
CALCULATE(
    MIN(Fact_WaterLevel[DistanceToDangerM]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    NOT ISBLANK(Fact_WaterLevel[DistanceToDangerM])
)
```

```dax
Co-Located 1Hr Rainfall (mm) =
VAR SelectedSites =
    FILTER(
        VALUES(Dim_Station[CoLocatedSiteKey]),
        NOT ISBLANK(Dim_Station[CoLocatedSiteKey])
    )
RETURN
IF(
    ISEMPTY(SelectedSites),
    BLANK(),
    CALCULATE(
        MAX(Fact_Rainfall[Rain1HrMm]),
        REMOVEFILTERS(Dim_Station),
        Fact_Rainfall[IsLatestReading] = 1,
        Fact_Rainfall[IsOfflineSensor] = FALSE(),
        NOT ISBLANK(Fact_Rainfall[Rain1HrMm]),
        TREATAS(SelectedSites, Dim_Station[CoLocatedSiteKey])
    )
)
```

```dax
Offline Sensor Count =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = TRUE()
) +
CALCULATE(
    DISTINCTCOUNT(Fact_Rainfall[StationKey]),
    Fact_Rainfall[IsLatestReading] = 1,
    Fact_Rainfall[IsOfflineSensor] = TRUE()
)
```

```dax
Partial Sensor Failure Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_Rainfall[StationKey]),
    Fact_Rainfall[IsLatestReading] = 1,
    Fact_Rainfall[HasPartialSensorFailure] = TRUE()
)
```

```dax
Stale Reading Stations (>120m) =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsStaleReading] = TRUE()
) +
CALCULATE(
    DISTINCTCOUNT(Fact_Rainfall[StationKey]),
    Fact_Rainfall[IsLatestReading] = 1,
    Fact_Rainfall[IsStaleReading] = TRUE()
)
```

```dax
Unconfigured or Uncertain Threshold Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[AlertStatus] IN {"NoThreshold", "ThresholdUncertain"}
)
```

```dax
Threshold Anomaly Stations =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[StationKey]),
    Dim_Station[ThresholdAnomalyFlag] = TRUE()
)
```

```dax
Disambiguated Collision Stations =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[StationKey]),
    Dim_Station[IdentityResolutionStatus] = "CollisionDisambiguatedByGraph"
)
```

```dax
Missing Source ID Stations =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[StationKey]),
    Dim_Station[IdentityResolutionStatus] = "MissingSourceId_GraphFallback"
)
```

```dax
Pipeline Freshness Lag (Min) =
VAR LatestIngestion =
    CALCULATE(
        MAX(Fact_WaterLevel[ReadingTimestampMYT]),
        Fact_WaterLevel[IsLatestReading] = 1
    )
RETURN
IF(
    ISBLANK(LatestIngestion),
    BLANK(),
    DATEDIFF(LatestIngestion, UTCNOW() + TIME(8, 0, 0), MINUTE)
)
```

---

## 6. Configure Row-Level Security (RLS), Sensitivity Label & Publish

### Step 6A: Configure RLS Roles
1. In Power BI Desktop, click **Modeling** tab -> **Manage roles** -> **+ New**.
2. Create these 6 roles:
   - **`Northern`**: Select `Dim_State` -> DAX filter `[RegionGroup] = "Northern"`
   - **`Central`**: Select `Dim_State` -> DAX filter `[RegionGroup] = "Central"`
   - **`Southern`**: Select `Dim_State` -> DAX filter `[RegionGroup] = "Southern"`
   - **`EastCoast`**: Select `Dim_State` -> DAX filter `[RegionGroup] = "EastCoast"`
   - **`EastMalaysia`**: Select `Dim_State` -> DAX filter `[RegionGroup] = "EastMalaysia"`
   - **`AllRegions`**: Leave all table filter expressions blank (unrestricted for Executive Risk Committee).
3. Click **Save**, then test via **Modeling -> View as** -> select **`Southern`** to confirm only Johor/Melaka/Negeri Sembilan appear.

### Step 6B: Apply Sensitivity Label & Publish
1. On Power BI Desktop **Home** ribbon, click **Sensitivity** -> select **`Internal-Operational-Banking`**.
2. Save your file as **`FloodTelemetry_Executive.pbix`**.
3. Click **Home -> Publish** -> choose workspace **`BCM Flood Risk Analytics`**.
4. Open **`https://app.powerbi.com`** -> navigate to **`BCM Flood Risk Analytics`**:
   - Click **Manage access** (top-right): assign `SG-FloodTel-Admins` = **Admin**, `SG-FloodTel-BCM-Analysts` = **Contributor** (or Viewer), and distribute a **Power BI App** with **Viewer** access to `SG-FloodTel-ExecReadOnly` (never Workspace Edit).
   - Click `...` next to `FloodTelemetry_Executive` semantic model -> **Security**: add regional BCM officers to their respective RLS roles and Executive Risk Committee to `AllRegions`.
   - Click `...` -> **Settings**: configure **Data source credentials** (OAuth2 organizational sign-in) and turn **Scheduled refresh = ON** (`8/day` on Pro or up to `48/day` on PPU/Fabric).
   - **After CAB `GATE-05` sign-off:** Open Semantic Model **Settings -> Endorsement and discovery** -> select **`Certified`** -> **Apply**.
