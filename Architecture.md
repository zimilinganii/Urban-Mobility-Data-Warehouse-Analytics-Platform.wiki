# Architecture

```mermaid
flowchart LR
  TLC[NYC TLC Parquet] --> PY[Python ingestion and validation]
  Zones[Taxi zone CSV] --> PY
  Weather[Optional weather API] --> PY
  PY --> B[Bronze source-aligned]
  B --> S[Silver canonical validated]
  S --> SQL[SQL Server staging and warehouse]
  SQL --> BI[Power BI]
  Git[GitHub, migrations, tests, CI/CD] -. governs .-> PY
```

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
