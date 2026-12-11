# ECCC Climate Dashboard: Star Schema in Tableau

Built a star-schema model and Tableau dashboard on 94,230 daily ECCC climate observation (6 Canadian cities, 1981-2023), with calculated fields for baseline anomalies, seasonal windows, data-quality checks and year counts. Tableau results match an independent calculation for all six cities.

![Dashboard](screenshots/eccc-climate-dashboard-tableau.png)

**Skilled Demonstrated: ** star-schema data modelling, Tableau relationships and LOD expressions, baseline/anomaly analytics, data-quality metrics, independent validation, documentation

## Key findings
 
Measured against each city's own 1981-2010 baseline (per calendar month), 2023 mean temperature ran:
 
| City | 2023 anomaly | Years above baseline (of 43) |
|---|---|---|
| Calgary | +2.1 C | 25 |
| Montreal | +2.0 C | 25 |
| Toronto | +1.9 C | 25 |
| Ottawa | +1.8 C | 21 |
| Halifax | +1.3 C | 26 |
| Vancouver | +0.6 C | 21 |
 
Vancouver, the only city on the Pacific coast, shows the smallest 2023 departure from its baseline.
 
## Why this project
 
I wanted a clean, reproducible example of the full analytics path on real public data: acquire and clean data, model it as a star schema, define reusable calculations, check them against an independent calculation, and present the result in a dashboard.
 

## Data

Source: Environment and Climate Change Canada, Historical Data (climate.weather.gc.ca), daily observations.

| City | Province | Stations stitched |
|---|---|---|
| Toronto | ON | Lester B. Pearson Int'l A (5097) to 2013, Toronto Int'l A (51459) after |
| Ottawa | ON | Ottawa CDA (4333) |
| Montreal | QC | Trudeau Int'l A (5415) to 2013, Trudeau Int'l (30165) after |
| Vancouver | BC | Vancouver Int'l A (889) to 2013, Vancouver Int'l A (51442) after |
| Halifax | NS | Stanfield Int'l A (6358) to 2012, Stanfield Int'l A (50620) after |
| Calgary | AB | Calgary Int'l A (2205) to 2012, Calgary Int'l A (50430) after |

ECCC retired several airport station IDs around 2012-2013 and continued the record under new IDs, so the original and successor stations are joined per city. `DimStation.Role` records which is which. Station moves and instrument changes can affect homogeneity; this project does not apply any homogenization.

## Model
 
```mermaid
erDiagram
    DimStation ||--o{ FactDailyObs : "StationID"
    DimDate ||--o{ FactDailyObs : "Date"
    FactDailyObs {
        int StationID
        date Date
        float MaxTemp_C
        float MinTemp_C
        float MeanTemp_C
        float TotalPrecip_mm
    }
    DimStation {
        int StationID
        string StationName
        string City
        string Province
        float Lat
        float Lon
        string Role
    }
    DimDate {
        date Date
        int Year
        int Month
        string MonthName
        int Quarter
        string Season
        bool IsMayOct
        bool IsJulSep
        int DayOfYear
    }
```
 
| Table | Rows | Grain |
|---|---|---|
| `FactDailyObs` | 94,230 | one row per station per day (missing observations kept as blanks so completeness can be measured) |
| `DimStation` | 11 | one row per station |
| `DimDate` | 15,705 | one row per calendar day, 1981-2023 |

## Calculated fields

See `calculations.md`. Summary:

| Field | Purpose |
|---|---|
| Baseline Mean Temp C | 1981-2010 mean temperature per city and calendar month (FIXED LOD) |
| Daily Temp Anomaly C | Daily mean temperature minus its city-month baseline |
| Baseline Annual Precip mm | 1981-2010 mean annual precipitation per city |
| Precip vs Baseline Pct | Precipitation as a percent change from baseline |
| Avg Precip May-Oct mm per Year | Seasonal-window precipitation (May-October) |
| Years Above Baseline | Count of years whose mean anomaly is above zero |
| Completeness Pct | Share of days with a recorded mean temperature |
| Precip Share Pct | Station/city share of total precipitation |

## Validation

Tableau results were checked against an independent calculation of the same definitions (computed separately from the raw ECCC files). All six cities matched on Years Above Baseline, Completeness and Avg May-October Precip.

| City | Completeness | Avg May-Oct precip (mm/yr) | Years above baseline |
|---|---|---|---|
| Calgary | 97.6% | 329.3 | 25 |
| Halifax | 98.6% | 628.1 | 26 |
| Montreal | 97.1% | 515.8 | 25 |
| Ottawa | 99.3% | 531.7 | 21 |
| Toronto | 98.2% | 424.9 | 25 |
| Vancouver | 98.3% | 349.9 | 21 |

## Limitations

- Completeness is below 100% (97-99%), so annual totals are slightly understated in years with gaps.
- Baseline period is 1981-2010 (WMO-style 30-year normal), so anomalies are by construction centred near zero over that period.
- One station per city is used; city values are not area averages.

## Repository contents
 
```
data/            star-schema CSVs (fact + two dimensions)
screenshots/     dashboard image
workbook/        Tableau workbook
calculations.md  calculated-field formulas, validation, DAX equivalents
```
 
## Next steps
 
- Power BI version of the same model with DAX measures.
- Station homogenization check at the 2012-2013 join year.
- Add area-weighted regional series.
 
## License
 
MIT, see [`LICENSE`](LICENSE).
