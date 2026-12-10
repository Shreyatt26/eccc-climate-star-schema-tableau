# ECCC Climate Dashboard: Star Schema in Tableau

A star-schema model and dashboard built on ECCC daily climate observations (6 Canadian cities, 1981-2023), with calculated fields for baseline anomalies, seasonal windows, data-quality checks and year counts.

![Dashboard](screenshots/eccc-climate-dashboard-tableau.png)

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

## Model (star schema)

- `FactDailyObs` (94,230 rows): StationID, Date, MaxTemp_C, MinTemp_C, MeanTemp_C, TotalPrecip_mm. Missing observations are kept as blanks so completeness can be measured.
- `DimStation` (11 rows): StationID, StationName, City, Province, Lat, Lon, Role.
- `DimDate` (15,705 rows): Date, Year, Month, MonthName, Quarter, Season, IsMayOct, IsJulSep, DayOfYear.

Relationships (Tableau): `FactDailyObs.StationID = DimStation.StationID`, `FactDailyObs.Date = DimDate.Date`.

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

Tableau results were checked against an independent calculation of the same definitions (computed separately from the raw ECCC files). All six cities matched on Years Above Baseline, Completeness and Avg May-Oct Precip.

## Notes and limitations

- Completeness is below 100% (97-99%), so annual totals are slightly understated in years with gaps.
- Baseline period is 1981-2010 (WMO-style 30-year normal), so anomalies are by construction centred near zero over that period.
- One station per city is used; city values are not area averages.
