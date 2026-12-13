# Power BI Semantic Model, DAX Measures & Governance

**Workspace:** `BCM Flood Risk Analytics` (Sensitivity Label: `Internal-Operational-Banking`)  
**Dataset Name:** `FloodTelemetry_Executive` (Endorsement: `Certified` after CAB `GATE-05`)  
**Specification Status:** `PROPOSED` (updated for `CanonicalStationKey`, `CoLocatedSiteKey`, duplicate `StationID` collision prevention, partial `-9999.0` quality handling, and indexed `ReadingTimestampUTC`; live Power BI refresh `REQUIRES VALIDATION`).

---

## 1. Star-Schema Semantic Model (Collision-Safe Keys)

- **`Dim_Station[StationKey]` (`CanonicalStationKey`):** Unique primary key (`{RF|WL}|{StateCode}|G:{GraphStationKey}` or `S:{SourceStationID}`). Duplicate source `StationID`s (e.g., `1832001` Felda Air Hitam vs. `1832001` Empangan Machap; `2027001`; `1835001`) occupy **separate rows** in `Dim_Station`, eliminating many-to-many join errors and double-counting.
- **`Dim_CoLocatedSite[CoLocatedSiteKey]` (`{StateCode}|{GraphStationKey}`):** Scopes graph identifiers by `StateCode` (and omits blank keys) so co-located river and rain gauges correlate cleanly without cross-state key collisions.
- **`Fact_WaterLevel`, `Fact_Rainfall`, and `Fact_AlertReviews`:** Join `Dim_Station` exclusively on `StationKey` (`1:N` single-direction).

```mermaid
erDiagram
    Dim_State ||--o{ Dim_Station : "StateCode (1:N)"
    Dim_State ||--o{ Fact_WaterLevel : "StateCode (1:N)"
    Dim_State ||--o{ Fact_Rainfall : "StateCode (1:N)"
    Dim_CoLocatedSite ||--o{ Dim_Station : "CoLocatedSiteKey (1:N)"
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
        string CoLocatedSiteKey PK
        string StateCode
        string GraphStationKey
        string District
    }
    Dim_Station {
        string StationKey PK
        string StationID
        string DatasetType
        string CoLocatedSiteKey FK
        string GraphStationKey
        string IdentityResolutionStatus
        string StateCode FK
        string NearbyBranchCode FK
        string MainBasin
        boolean ThresholdAnomalyFlag
        string ThresholdAnomalyType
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
        string StationID
        string IdentityResolutionStatus
        date PartitionDate FK
        datetime ReadingTimestampMYT
        decimal WaterLevelM
        decimal DangerM
        decimal DistanceToDangerM
        string AlertStatus
        boolean ThresholdAnomalyFlag
        string ThresholdAnomalyType
        string ThresholdValidationStatus
        boolean IsOfflineSensor
        boolean IsStaleReading
        int ReadingAgeMinutes
        int IsLatestReading
    }
    Fact_Rainfall {
        string CompositeKey PK
        string StationKey FK
        string StateCode FK
        string StationID
        string IdentityResolutionStatus
        date PartitionDate FK
        datetime ReadingTimestampMYT
        decimal Rain1HrMm
        decimal RainMidnightMm
        string RainfallSeverity
        string DataQualityStatus
        boolean HasPartialSensorFailure
        int HistoricalValidDaysCount
        boolean IsOfflineSensor
        boolean IsStaleReading
        int ReadingAgeMinutes
        int IsLatestReading
    }
    Fact_AlertReviews {
        string AlertDedupKey PK
        string StationKey FK
        string StationID
        string IdentityResolutionStatus
        string Severity
        string ReviewStatus
        int AnalystRiskScore
    }
```

---

## 2. Option B / C Production SharePoint Ingestion (`OData.Feed` + Incremental Refresh)

> **High-Volume SharePoint Protection:** At `~1,800`–`~2,500` stations × `24` runs/day = `~43k`–`~60k` rows/day, `SharePoint.Tables([ApiVersion = 15])` pulls all columns across all rows and hits throttling. Use **`OData.Feed`** against `_api/web/lists/getbytitle('...')/items` with `$select`, `$top=5000`, and **Power BI Incremental Refresh** (`RangeStart` / `RangeEnd` on **indexed** `ReadingTimestampUTC`). Select `StationKey` directly from SharePoint (never reconstruct `"WL_" & [StationID]`, which is `SUPERSEDED`).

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

*(Mirror the exact `OData.Feed` + `Incremental Refresh` pattern for `Rainfall_Readings_Log` selecting `StationKey`, `StationID`, `GraphStationKey`, `IdentityResolutionStatus`, `Rain1HrMm`, `RainMidnightMm`, `RainfallSeverity`, `DataQualityStatus`, `HasPartialSensorFailure`, `HistoricalValidDaysCount`, `IsOfflineSensor`, `IsStaleReading`, `ReadingAgeMinutes`, `IsLatestReading`.)*

---

## 3. Option A Conditional Power Query M Ingestion (`Web.Contents`)

> **Conditional Alternative Only:** Used only if `HTTP` connector is prohibited and Power BI PPU/Fabric (`48/day`) + outbound web refresh are approved. Anchors static root `"https://publicinfobanjir.water.gov.my"` with `RelativePath` + `Query` + **Anonymous** auth, and applies the same `CanonicalStationKey`, space-preserving `SG MUAR` graph extraction, `0.00` valid threshold handling, `NoThreshold`/`ThresholdUncertain`, and partial `-9999.0` separation rules.

```powerquery
// Conditional Option A Water Level Query (aligned with CanonicalStationKey & threshold rules)
let
    SafeNum = (txt as nullable text) as nullable number =>
        let
            cleaned = if txt = null then "" else Text.Trim(Text.Replace(txt, ",", "")),
            parsed = if cleaned = "" or cleaned = "-" or Text.Upper(cleaned) = "N/A" then null else try Number.FromText(cleaned) otherwise null
        in
            if parsed = null or parsed <= -999 then null else Number.Round(parsed, 2),

    NormalizeGraph = (rawHtml as text) as text =>
        let
            split = Text.Split(rawHtml, "stationid="),
            after = if List.Count(split) > 1 then split{1} else "",
            beforeSingle = Text.BeforeDelimiter(after, "'"),
            beforeDouble = Text.BeforeDelimiter(beforeSingle, """"),
            beforeAmp = Text.Trim(Text.BeforeDelimiter(beforeDouble, "&")),
            trimmedUnder = Text.TrimEnd(beforeAmp, {"_"}),
            upper = Text.Upper(trimmedUnder)
        in
            Text.Combine(List.Select(Text.Split(upper, " "), each _ <> ""), "_"),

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
                    IsPlaceholder = List.Contains({"", "no data", "-", "n/a", "null"}, Text.Lower(StationId)),
                    WlCellRaw = if List.Count(RawCells) >= 8 then RawCells{7} else "",
                    GraphKey = NormalizeGraph(WlCellRaw),
                    StationKey = if GraphKey <> "" then "WL|" & StateCode & "|G:" & GraphKey else if not IsPlaceholder then "WL|" & StateCode & "|S:" & Text.Upper(StationId) else "",
                    WlVal = if List.Count(TextCells) >= 8 then SafeNum(TextCells{7}) else null,
                    NormVal = if List.Count(TextCells) >= 9 then SafeNum(TextCells{8}) else null,
                    AlertVal = if List.Count(TextCells) >= 10 then SafeNum(TextCells{9}) else null,
                    WarnVal = if List.Count(TextCells) >= 11 then SafeNum(TextCells{10}) else null,
                    DangerVal = if List.Count(TextCells) >= 12 then SafeNum(TextCells{11}) else null,
                    AllMissing = NormVal = null and AlertVal = null and WarnVal = null and DangerVal = null,
                    AllZeroCrit = AlertVal = 0 and WarnVal = 0 and DangerVal = 0,
                    CritMissing = AlertVal = null or WarnVal = null or DangerVal = null,
                    CritNonMono = not AllZeroCrit and not CritMissing and not (AlertVal < WarnVal and WarnVal < DangerVal),
                    NormOut = not AllMissing and not AllZeroCrit and not CritMissing and not CritNonMono and NormVal <> null and NormVal >= AlertVal,
                    Status = if WlVal = null then "Offline"
                        else if AllMissing or AllZeroCrit then "NoThreshold"
                        else if CritMissing then "ThresholdUncertain"
                        else if CritNonMono then (if WlVal < List.Min({AlertVal, WarnVal, DangerVal}) then "Normal" else "ThresholdUncertain")
                        else if WlVal >= DangerVal then "Danger"
                        else if WlVal >= WarnVal then "Warning"
                        else if WlVal >= AlertVal then "Alert"
                        else "Normal",
                    Anomaly = AllMissing or AllZeroCrit or CritMissing or CritNonMono or NormOut,
                    RawTime = if List.Count(TextCells) >= 7 then TextCells{6} else "",
                    DatePart = Text.Split(Text.BeforeDelimiter(RawTime, " "), "/"),
                    TimePart = Text.AfterDelimiter(RawTime, " "),
                    IsoTs = if List.Count(DatePart) = 3 then DatePart{2} & "-" & DatePart{1} & "-" & DatePart{0} & "T" & TimePart & ":00+08:00" else ""
                in
                    [
                        CompositeKey = StationKey & "|" & IsoTs,
                        StationKey = StationKey,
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
                        DistanceToDangerM = if WlVal <> null and DangerVal <> null and not AllMissing and not AllZeroCrit and not CritMissing and not CritNonMono then Number.Round(DangerVal - WlVal, 2) else null,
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
// Conditional Option A Rainfall Query (Stg_Rainfall)
let
    SafeRain = (txt as nullable text) as nullable number =>
        let
            cleaned = if txt = null then "" else Text.Trim(Text.Replace(txt, ",", "")),
            parsed = if cleaned = "" or cleaned = "-" or Text.Upper(cleaned) = "N/A" then null else try Number.FromText(cleaned) otherwise null
        in
            if parsed = null or parsed <= -999 or parsed < 0 then null else Number.Round(parsed, 2),

    NormalizeGraph = (rawHtml as text) as text =>
        let
            split = Text.Split(rawHtml, "stationid="),
            after = if List.Count(split) > 1 then split{1} else "",
            beforeSingle = Text.BeforeDelimiter(after, "'"),
            beforeDouble = Text.BeforeDelimiter(beforeSingle, """"),
            beforeAmp = Text.Trim(Text.BeforeDelimiter(beforeDouble, "&")),
            trimmedUnder = Text.TrimEnd(beforeAmp, {"_"}),
            upper = Text.Upper(trimmedUnder)
        in
            Text.Combine(List.Select(Text.Split(upper, " "), each _ <> ""), "_"),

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
                    IsPlaceholder = List.Contains({"", "no data", "-", "n/a", "null"}, Text.Lower(StationId)),
                    MidCellRaw = if List.Count(RawCells) >= 13 then RawCells{12} else "",
                    GraphKey = NormalizeGraph(MidCellRaw),
                    StationKey = if GraphKey <> "" then "RF|" & StateCode & "|G:" & GraphKey else if not IsPlaceholder then "RF|" & StateCode & "|S:" & Text.Upper(StationId) else "",
                    Rain1Hr = if List.Count(CleanCells) >= 13 then SafeRain(CleanCells{12}) else null,
                    RainMidnight = if List.Count(CleanCells) >= 12 then SafeRain(CleanCells{11}) else null,
                    IsOffline = (Rain1Hr = null and RainMidnight = null),
                    Severity = if IsOffline then "Offline" else if Rain1Hr = null then "Unavailable" else if Rain1Hr >= 60 then "VeryHeavy" else if Rain1Hr >= 30 then "Heavy" else if Rain1Hr >= 11 then "Moderate" else if Rain1Hr >= 1 then "Light" else "None",
                    RawTime = if List.Count(CleanCells) >= 5 then CleanCells{4} else "",
                    DatePart = Text.Split(Text.BeforeDelimiter(RawTime, " "), "/"),
                    TimePart = Text.AfterDelimiter(RawTime, " "),
                    IsoTs = if List.Count(DatePart) = 3 then DatePart{2} & "-" & DatePart{1} & "-" & DatePart{0} & "T" & TimePart & "+08:00" else ""
                in
                    [
                        CompositeKey = StationKey & "|" & IsoTs,
                        StationKey = StationKey,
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

## 4. Production DAX Measures (Collision-Safe, Null-Safe & Quality Reporting)

All measures filter `IsLatestReading = 1` and count/aggregate over unique **`StationKey`** (never `StationID`), preventing double-counting or cross-station collisions.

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

Partial Sensor Failure Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_Rainfall[StationKey]),
    Fact_Rainfall[IsLatestReading] = 1,
    Fact_Rainfall[HasPartialSensorFailure] = TRUE()
)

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

Unconfigured or Uncertain Threshold Stations =
CALCULATE(
    DISTINCTCOUNT(Fact_WaterLevel[StationKey]),
    Fact_WaterLevel[IsLatestReading] = 1,
    Fact_WaterLevel[AlertStatus] IN {"NoThreshold", "ThresholdUncertain"}
)

Threshold Anomaly Stations =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[StationKey]),
    Dim_Station[ThresholdAnomalyFlag] = TRUE()
)

Disambiguated Collision Stations =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[StationKey]),
    Dim_Station[IdentityResolutionStatus] = "CollisionDisambiguatedByGraph"
)

Missing Source ID Stations =
CALCULATE(
    DISTINCTCOUNT(Dim_Station[StationKey]),
    Dim_Station[IdentityResolutionStatus] = "MissingSourceId_GraphFallback"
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
4. **Endorsement:** Dataset marked **Certified** after CAB `GATE-05` sign-off so Copilot Studio / Executive packs do not drift to shadow copies.
