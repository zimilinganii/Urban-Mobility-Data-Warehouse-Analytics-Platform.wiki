# Data Sources

| Source | Format | Purpose |
|---|---|---|
| NYC TLC Taxi Trip Record Data | Parquet | Primary trip/event data |
| NYC Taxi Zone Lookup | CSV | Location, borough, zone, and service-zone reference data |
| Open-Meteo historical weather | JSON/API | Optional weather enrichment |

Start with a small representative period. Compare multiple years before finalising the canonical schema. Record coverage, fields, types, nulls, duplicates, suspicious values, and comparability caveats. Do not artificially dirty source data or assume historical schemas are identical.
