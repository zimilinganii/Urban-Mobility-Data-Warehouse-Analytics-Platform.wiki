# Architecture

```mermaid
flowchart LR
  Dev[Windows DEV environment] --> PY[Python 3.13.5]
  TLC[NYC TLC Parquet] --> PY
  Zones[Taxi zone CSV] --> PY
  Weather[Optional weather API] --> PY
  PY --> B[Bronze source-aligned]
  B --> S[Silver canonical validated]
  S --> SQL[SQL Server Developer Edition]
  SQL --> DB[UrbanMobilityDW_DEV]
  DB --> BI[Power BI Desktop]
  Git[GitHub, migrations, tests, CI/CD] -. governs .-> PY
```

The initial implementation is local DEV end to end. TEST and PROD will use the same code and model later, with environment-specific configuration.

## Component responsibilities

## Medallion Architecture

The platform uses a Bronze/Silver/Gold Medallion Architecture for data processing. Bronze preserves source-aligned files, Silver produces validated canonical data, and Gold contains the SQL Server dimensional warehouse and analytics views.

| Component | Responsibility |
|---|---|
| Python | Ingestion, validation, metadata, and loading utilities |
| Parquet | Bronze/Silver partitioned storage |
| SQL Server | Dimensional warehouse and analytical SQL |
| Flyway | Versioned schema migrations |
| dbt | SQL models, tests, lineage, and documentation where useful |
| Airflow | Scheduling, dependencies, retries, and backfills |
| Docker | Reproducible local services as the platform matures |
| pytest | Automated Python tests |
| GitHub Actions | CI/CD automation |
| Power BI | Semantic model and analysis |
