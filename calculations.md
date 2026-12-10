# Tableau calculated fields

Field names as they appear in the data pane (CSV underscores become spaces in Tableau).

```
// Baseline Mean Temp C
{ FIXED [City], [Month Name] : AVG(IF [Year] >= 1981 AND [Year] <= 2010 THEN [MeanTemp C] END) }

// Daily Temp Anomaly C
[MeanTemp C] - [Baseline Mean Temp C]

// Baseline Annual Precip mm
{ FIXED [City] : SUM(IF [Year] >= 1981 AND [Year] <= 2010 THEN [TotalPrecip mm] END) / 30 }

// Precip vs Baseline Pct
SUM([TotalPrecip mm]) / AVG([Baseline Annual Precip mm]) - 1

// Completeness Pct
COUNT([MeanTemp C]) / COUNT([Date])

// Years Above Baseline
COUNTD(IF { FIXED [City], [Year] : AVG([Daily Temp Anomaly C]) } > 0 THEN [Year] END)

// Avg Precip May-Oct mm per Year
SUM(IF CONTAINS("May Jun Jul Aug Sep Oct", LEFT([Month Name], 3)) THEN [TotalPrecip mm] END) / COUNTD([Year])

// Precip Share Pct
SUM([TotalPrecip mm]) / TOTAL(SUM([TotalPrecip mm]))
```

# Validation results (Tableau = independent check)

| City | Completeness | Avg May-Oct precip (mm/yr) | Years above baseline (of 43) |
|---|---|---|---|
| Calgary | 97.555% | 329.3 | 25 |
| Halifax | 98.612% | 628.1 | 26 |
| Montreal | 97.147% | 515.8 | 25 |
| Ottawa | 99.280% | 531.7 | 21 |
| Toronto | 98.192% | 424.9 | 25 |
| Vancouver | 98.319% | 349.9 | 21 |

# Power BI / DAX equivalents (to build next)

```dax
Mean Temp = AVERAGE(FactDailyObs[MeanTemp_C])
Total Precip = SUM(FactDailyObs[TotalPrecip_mm])

Baseline Mean Temp =
CALCULATE([Mean Temp], DimDate[Year] >= 1981 && DimDate[Year] <= 2010)

Temp Anomaly C = [Mean Temp] - [Baseline Mean Temp]

Baseline Annual Precip =
AVERAGEX(
    FILTER(ALL(DimDate[Year]), DimDate[Year] >= 1981 && DimDate[Year] <= 2010),
    [Total Precip]
)

Precip vs Baseline % = DIVIDE([Total Precip] - [Baseline Annual Precip], [Baseline Annual Precip])

Completeness % =
DIVIDE(
    CALCULATE(COUNTROWS(FactDailyObs), FactDailyObs[MeanTemp_C] <> BLANK()),
    COUNTROWS(FactDailyObs)
)

Years Above Baseline =
COUNTROWS(FILTER(VALUES(DimDate[Year]), [Temp Anomaly C] > 0))

Precip Share % = DIVIDE([Total Precip], CALCULATE([Total Precip], ALL(DimStation)))
```

Note: the Tableau baseline is per city and calendar month. In DAX, `[Baseline Mean Temp]` respects the Month filter in the visual, so a monthly table gives the same behavior; a yearly-only visual averages across months, which differs slightly from Tableau's day-level anomaly average.
