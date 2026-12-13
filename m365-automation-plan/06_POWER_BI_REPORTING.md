# Power BI Semantic Model, DAX Measures & Governance

**Workspace:** `BCM Flood Risk Analytics` (Sensitivity Label: `Internal-Operational-Banking`)  
**Dataset Name:** `FloodTelemetry_Executive` (Endorsement: `Certified`)

---

## 1. Star-Schema Semantic Model

`Fact_WaterLevel` and `Fact_Rainfall` correlate co-located river and rain gauges cleanly via `Dim_CoLocatedSite` (`GraphStationKey`, stripped of trailing `_` such as `2626003_` -> `2626003`), while `Fact_AlertReviews` joins `Dim_Station` unambiguously on `StationKey` (`{RF|WL}_{StationID}`).

```mermaid
erDiagram
    Dim_State ||--o{ Dim_Station : "StateCode (1:N)"
    Dim_State ||--o{ Fact_WaterLevel : "StateCode (1:N)"
    Dim_State ||--o{ Fact_Rainfall : "StateCode (1:N)"
    Dim_CoLocatedSite ||--o{ Dim_Station : "GraphStationKey (1:N)"
    Dim_Station ||--o{ Fact_WaterLevel : "StationKey (1:N)"
    Dim_Station ||--o{ Fact_Rainfall : "StationKey (1:N)"
    Dim_Branch ||--o{ Dim_Station : "NearbyBranchCode (1:N)"
    Dim_Date ||--o{ Fact_WaterLevel : "PartitionDate (1:N)"
    Dim_Date ||--o{ Fact_Rainfall : "PartitionDate (1:N)"
    Dim_Station ||--o{ Fact_AlertReviews : "StationKey (1:N)"

    Dim_State {
        string StateCode PK
        string StateName
        string RegionGroup
        string RolloutWave
    }
    Dim_CoLocatedSite {
        string GraphStationKey PK
        string District
    }
    Dim_Station {
        string StationKey PK
        string StationID
        string DatasetType
        string GraphStationKey FK
        string StateCode FK
        string NearbyBranchCode FK
        string MainBasin
        boolean ThresholdAnomalyFlag
    }
    Dim_Branch {
        string NearbyBranchCode PK
        string NearbyBranchName
        string BranchCriticality
        string RegionGroup
    }
    Dim_Date {
        date PartitionDate PK
        int Year
        int Month
        string MonsoonSeason
    }
    Fact_WaterLevel {
        string CompositeKey PK
        string StationKey FK
        string StateCode FK
        date PartitionDate FK
        datetime ReadingTimestampMYT
        decimal WaterLevelM
        decimal DangerM
        decimal DistanceToDangerM
        string AlertStatus
        boolean IsOfflineSensor
        int IsLatestReading
    }
    Fact_Rainfall {
        string CompositeKey PK
        string StationKey FK
        string StateCode FK
        date PartitionDate FK
        datetime ReadingTimestampMYT
        decimal Rain1HrMm
        decimal RainMidnightMm
        string RainfallSeverity
        boolean IsOfflineSensor
        int IsLatestReading
    }
    Fact_AlertReviews {
        string AlertDedupKey PK
        string StationKey FK
        string StationID
        string Severity
        string ReviewStatus
        int AnalystRiskScore
    }
```

---

## 2. Option B / C Production SharePoint Ingestion (`OData.Feed` + Incremental Refresh)

> **High-Volume SharePoint Protection:** At `~1,800` stations × `24` runs/day = `~43,200` rows/day (`~302,400` rows over 7 active days), `SharePoint.Tables([ApiVersion = 15])` pulls all columns across all rows on every refresh and times out or hits throttling. Use **`OData.Feed`** against `_api/web/lists/getbytitle('...')/items` with `$select`, `$top=5000`, and **Power BI Incremental Refresh** (`RangeStart` / `RangeEnd` on `ReadingTimestampUTC`). Reserve `SharePoint.Tables` strictly for small dimension lists (`State_Config`, `Stations_Master`, `Alert_Review_Queue`).

```powerquery
// Define RangeStart and RangeEnd (DateTime) Power BI Incremental Refresh parameters
let
    RangeStartUtc = DateTime.ToText(DateTimeZone.RemoveZone(DateTimeZone.From(RangeStart)), "yyyy-MM-ddTHH:mm:ssZ"),
    RangeEndUtc = DateTime.ToText(DateTimeZone.RemoveZone(DateTimeZone.From(RangeEnd)), "yyyy-MM-ddTHH:mm:ssZ"),
    FeedUrl = "https://<tenant>.sharepoint.com/sites/BCM-FloodTelemetry/_api/web/lists/getbytitle('WaterLevel_Readings_Log')/items"
        & "?$select=Id,Title,StationID,GraphStationKey,StateCode,MainBasin,ReadingTimestampISO,ReadingTimestampUTC,PartitionDate,WaterLevelM,NormalM,AlertM,WarningM,DangerM,AlertStatus,DistanceToDangerM,ThresholdAnomalyFlag,IsOfflineSensor,IsLatestReading"
        & "&$filter=ReadingTimestampUTC ge datetime'" & RangeStartUtc & "' and ReadingTimestampUTC lt datetime'" & RangeEndUtc & "'"
        & "&$top=5000",
    Source = OData.Feed(FeedUrl, null, [Implementation = "2.0"]),
    Typed = Table.TransformColumnTypes(Source, {
        {"Title", type text},
        {"StationID", type text},
        {"GraphStationKey", type text},
        {"StateCode", type text},
        {"ReadingTimestampUTC", type datetime},
        {"WaterLevelM", type number},
        {"DangerM", type number},
        {"DistanceToDangerM", type number},
        {"ThresholdAnomalyFlag", type logical},
        {"IsOfflineSensor", type logical},
        {"IsLatestReading", Int64.Type}
    }),
    WithStationKey = Table.AddColumn(Typed, "StationKey", each "WL_" & [StationID], type text)
in
    WithStationKey
```

*(Mirror the exact `OData.Feed` + `Incremental Refresh` pattern for `Rainfall_Readings_Log` selecting `Rain1HrMm`, `RainMidnightMm`, `RainfallSeverity`, `IsOfflineSensor`, `IsLatestReading`, and adding `StationKey = "RF_" & [StationID]`.)*

---

## 3. Option A Power Query M Ingestion (`Web.Contents` Hardened for Water Level & Rainfall)

> **Power BI Service Constraint:** Anchor the static root `"https://publicinfobanjir.water.gov.my"` with `RelativePath` + `Query` and configure Credentials as **Anonymous** so scheduled refresh succeeds (`8/day` Pro; `48/day` PPU/Fabric) with `Referer` and `User-Agent` headers.

```powerquery
// Hardened Option A Water Level Query (handles single/double-space <tr class='item'>, "-" nulls, GraphStationKey, top-down AlertStatus)
let
    SafeNum = (txt as nullable text) as nullable number =>
        let
            cleaned = if txt = null then "" else Text.Trim(Text.Replace(txt, ",", "")),
            parsed = if cleaned = "" or cleaned = "-" or Text.Upper(cleaned) = "N/A" then null else try Number.FromText(cleaned) otherwise null
        in
            if parsed = null or parsed <= -999 then null else Number.Round(parsed, 2),

    GetStateWaterLevel = (StateCode as text) as table =>
        let
            RawBinary = Web.Contents(
                "https://publicinfobanjir.water.gov.my",
                [
                    RelativePath = "aras-air/data-paras-air/aras-air-data/",
                    Query = [state = StateCode, district = "ALL", station = "ALL"],
                    Headers = [
                        #"Referer" = "https://publicinfobanjir.water.gov.my/aras-air/data-paras-air/?state=" & StateCode & "&type=NEGERI",
                        #"User-Agent" = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
                        #"Accept" = "text/html,application/xhtml+xml",
                        #"Cache-Control" = "no-cache"
                    ],
                    ManualStatusHandling = {403, 429, 503}
                ]
            ),
            HtmlText = Text.FromBinary(RawBinary, TextEncoding.Utf8),
            HasTable = Text.Contains(HtmlText, "normaltable1"),
            NormalizedItems = if HasTable then Text.Replace(Text.Replace(HtmlText, "<tr  class='item'>", "<tr class='item'>"), "<tr class=""item"">", "<tr class='item'>") else "",
            RowChunks = if HasTable then List.Skip(Text.Split(NormalizedItems, "<tr class='item'>"), 1) else {},
            ParsedRows = List.Transform(RowChunks, (chunk) =>
                let
                    RawCells = List.Skip(Text.Split(chunk, "<td"), 1),
                    TextCells = List.Transform(RawCells, (c) => Text.Trim(Html.Table("<table><tr><td" & c & "</tr></table>", {{"Val", ":root"}}){0}[Val])),
                    StationId = if List.Count(TextCells) >= 2 then Text.Trim(Text.From(TextCells{1})) else "",
                    WlCellRaw = if List.Count(RawCells) >= 8 then RawCells{7} else "",
                    GraphSplit = Text.Split(WlCellRaw, "stationid="),
                    GraphKeyRaw = if List.Count(GraphSplit) > 1 then Text.BeforeDelimiter(Text.BeforeDelimiter(GraphSplit{1}, "'"), """") else StationId,
                    GraphKey = Text.TrimEnd(GraphKeyRaw, {"_"}),
                    WlVal = if List.Count(TextCells) >= 8 then SafeNum(TextCells{7}) else null,
                    NormVal = if List.Count(TextCells) >= 9 then SafeNum(TextCells{8}) else null,
                    AlertVal = if List.Count(TextCells) >= 10 then SafeNum(TextCells{9}) else null,
                    WarnVal = if List.Count(TextCells) >= 11 then SafeNum(TextCells{10}) else null,
                    DangerVal = if List.Count(TextCells) >= 12 then SafeNum(TextCells{11}) else null,
                    Status = if WlVal = null then "Offline"
                        else if DangerVal <> null and DangerVal > 0 and WlVal >= DangerVal then "Danger"
                        else if WarnVal <> null and WarnVal > 0 and WlVal >= WarnVal then "Warning"
                        else if AlertVal <> null and AlertVal > 0 and WlVal >= AlertVal then "Alert"
                        else "Normal",
                    Anomaly = (AlertVal = null or AlertVal <= 0 or WarnVal = null or WarnVal <= 0 or DangerVal = null or DangerVal <= 0)
                        or (DangerVal <= WarnVal or WarnVal <= AlertVal or (NormVal <> null and AlertVal <= NormVal)),
                    RawTime = if List.Count(TextCells) >= 7 then TextCells{6} else "",
                    DatePart = Text.Split(Text.BeforeDelimiter(RawTime, " "), "/"),
                    TimePart = Text.AfterDelimiter(RawTime, " "),
                    IsoTs = if List.Count(DatePart) = 3 then DatePart{2} & "-" & DatePart{1} & "-" & DatePart{0} & "T" & TimePart & ":00+08:00" else ""
                in
                    [
                        CompositeKey = StationId & "|" & IsoTs,
                        StationKey = "WL_" & StationId,
                        StateCode = StateCode,
                        StationID = StationId,
                        GraphStationKey = GraphKey,
                        StationName = if List.Count(TextCells) >= 3 then TextCells{2} else null,
                        District = if List.Count(TextCells) >= 4 then TextCells{3} else null,
                        MainBasin = if List.Count(TextCells) >= 5 then TextCells{4} else null,
                        ReadingTimestampISO = IsoTs,
                        WaterLevelM = WlVal,
                        NormalM = NormVal,
                        AlertM = AlertVal,
                        WarningM = WarnVal,
                        DangerM = DangerVal,
                        AlertStatus = Status,
                        DistanceToDangerM = if WlVal <> null and DangerVal <> null and DangerVal > 0 then Number.Round(DangerVal - WlVal, 2) else null,
                        ThresholdAnomalyFlag = Anomaly,
                        IsOfflineSensor = (Status = "Offline")
                    ]
            )
        in
            Table.FromRecords(ParsedRows)
in
    GetStateWaterLevel
```

```powerquery
// Companion Option A Rainfall Query (Stg_Rainfall)
let
    SafeRain = (txt as nullable text) as nullable number =>
        let
            cleaned = if txt = null then "" else Text.Trim(Text.Replace(txt, ",", "")),
            parsed = if cleaned = "" or cleaned = "-" or Text.Upper(cleaned) = "N/A" then null else try Number.FromText(cleaned) otherwise null
        in
            if parsed = null or parsed <= -999 or parsed < 0 then null else Number.Round(parsed, 2),

    GetStateRainfall = (StateCode as text) as table =>
        let
            RawBinary = Web.Contents(
                "https://publicinfobanjir.water.gov.my",
                [
                    RelativePath = "wp-content/themes/shapely/agency/searchresultrainfall.php",
                    Query = [state = StateCode, district = "ALL", station = "ALL", loginStatus = "0", language = "0"],
                    Headers = [
                        #"Referer" = "https://publicinfobanjir.water.gov.my/hujan/data-hujan/?state=" & StateCode & "&type=NEGERI",
                        #"User-Agent" = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36",
                        #"Accept" = "text/html,application/xhtml+xml",
                        #"Cache-Control" = "no-cache"
                    ],
                    ManualStatusHandling = {403, 429, 503}
                ]
            ),
            HtmlText = Text.FromBinary(RawBinary, TextEncoding.Utf8),
            HasTable = Text.Contains(HtmlText, "normaltable1"),
            RowChunks = if HasTable then List.Skip(Text.Split(HtmlText, "<td data-th='No'"), 1) else {},
            ParsedRows = List.Transform(RowChunks, (chunk) =>
                let
                    RawCells = Text.Split("<td data-th='No'" & chunk, "<td"),
                    CleanCells = List.Transform(List.Skip(RawCells, 1), (c) => Text.Trim(Html.Table("<table><tr><td" & c & "</tr></table>", {{"Val", ":root"}}){0}[Val])),
                    StationId = if List.Count(CleanCells) >= 2 then Text.Trim(Text.From(CleanCells{1})) else "",
                    MidCellRaw = if List.Count(RawCells) >= 13 then RawCells{12} else "",
                    GraphSplit = Text.Split(MidCellRaw, "stationid="),
                    GraphKeyRaw = if List.Count(GraphSplit) > 1 then Text.BeforeDelimiter(Text.BeforeDelimiter(GraphSplit{1}, "'"), """") else StationId,
                    GraphKey = Text.TrimEnd(GraphKeyRaw, {"_"}),
                    Rain1Hr = if List.Count(CleanCells) >= 13 then SafeRain(CleanCells{12}) else null,
                    RainMidnight = if List.Count(CleanCells) >= 12 then SafeRain(CleanCells{11}) else null,
                    IsOffline = (Rain1Hr = null and RainMidnight = null),
                    Severity = if IsOffline then "Offline" else if Rain1Hr >= 60 then "VeryHeavy" else if Rain1Hr >= 30 then "Heavy" else if Rain1Hr >= 11 then "Moderate" else if Rain1Hr >= 1 then "Light" else "None",
                    RawTime = if List.Count(CleanCells) >= 5 then CleanCells{4} else "",
                    DatePart = Text.Split(Text.BeforeDelimiter(RawTime, " "), "/"),
                    TimePart = Text.AfterDelimiter(RawTime, " "),
                    IsoTs = if List.Count(DatePart) = 3 then DatePart{2} & "-" & DatePart{1} & "-" & DatePart{0} & "T" & TimePart & "+08:00" else ""
                in
                    [
                        CompositeKey = StationId & "|" & IsoTs,
                        StationKey = "RF_" & StationId,
                        StateCode = StateCode,
                        StationID = StationId,
                        GraphStationKey = GraphKey,
                        StationName = if List.Count(CleanCells) >= 3 then CleanCells{2} else null,
                        District = if List.Count(CleanCells) >= 4 then CleanCells{3} else null,
                        ReadingTimestampISO = IsoTs,
                        RainMidnightMm = RainMidnight,
                        Rain1HrMm = Rain1Hr,
                        RainfallSeverity = Severity,
                        IsOfflineSensor = IsOffline
                    ]
            )
        in
            Table.FromRecords(ParsedRows)
in
    GetStateRainfall
```

---

## 4. Production DAX Measures (Null, Sentinel & Cross-Station Safe)

All measures filter `IsLatestReading = 1` and strictly exclude offline sensors. Note `REMOVEFILTERS(Dim_Station)` in `Co-Located 1Hr Rainfall (mm)` so Water Level table rows (`WL_*`) cleanly retrieve co-located Rainfall readings (`RF_*`) sharing the same `GraphStationKey`.

```dax
Active Danger Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    Fact_WaterLevel[AlertStatus] = "Danger"
)

Active Warning Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    Fact_WaterLevel[AlertStatus] = "Warning"
)

Active Danger or Warning Basins =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[MainBasin]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    Fact_WaterLevel[AlertStatus] IN {"Danger", "Warning"},
    NOT ISBLANK(Dim_Station[MainBasin])
)

Latest Water Level (m) =
CALCULATE(
    AVERAGE(Fact_WaterLevel[WaterLevelM]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    NOT ISBLANK(Fact_WaterLevel[WaterLevelM])
)

Min Distance to Danger (m) =
CALCULATE(
    MIN(Fact_WaterLevel[DistanceToDangerM]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[IsOfflineSensor] = FALSE(),
    NOT ISBLANK(Fact_WaterLevel[DistanceToDangerM])
)

Co-Located 1Hr Rainfall (mm) =
VAR SelectedGraphKeys =
    VALUES(Dim_Station[GraphStationKey])
RETURN
IF(
    ISEMPTY(SelectedGraphKeys),
    BLANK(),
    CALCULATE(
        MAX(Fact_Rainfall[Rain1HrMm]),
        REMOVEFILTERS(Dim_Station),
        Fact_Rainfall[IsLatestReading] = 1,
        Fact_Rainfall[IsOfflineSensor] = FALSE(),
        TREATAS(SelectedGraphKeys, Dim_Station[GraphStationKey])
    )
)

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

Threshold Anomaly Stations =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[StationKey]),
    Dim_Station[ThresholdAnomalyFlag] = TRUE()
)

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

## 5. Power BI Governance & Row-Level Security (RLS)

1. **Workspace RBAC:** `SG-FloodTel-Admins` = Workspace Admin; `SG-FloodTel-BCM-Analysts` = Contributor/Viewer; `SG-FloodTel-ExecReadOnly` = Viewer via Power BI App (no direct workspace edit rights).
2. **Row-Level Security (RLS):** Regional BCM officers assigned roles on `Dim_State[RegionGroup]` (`Northern`, `Central`, `Southern`, `EastCoast`, `EastMalaysia`); Executive Risk Committee receives unrestricted `AllRegions` role.
3. **Sensitivity Labels & Export Control:** Dataset carries `Internal-Operational-Banking` label inherited from `Alert_Review_Queue` / `Dim_Branch`, disabling unencrypted Excel/CSV exports for `Viewer` roles in the Power BI Admin Portal.
4. **Endorsement:** Dataset marked **Certified** after CAB **GATE-05** sign-off so Copilot Studio / Executive packs do not drift to shadow copies.
