# Diagrams

## Data modelling diagrams

The conceptual, logical, and physical modelling diagrams are maintained on [[Data Modelling]]. They show the progression from business concepts to the proposed SQL Server star schema.

## DEV environment flow

```mermaid
flowchart LR
  VS[VS Code] --> VENV[Python .venv]
  VENV --> ING[Ingestion script]
  ING --> B[Bronze Parquet]
  B --> S[Silver Parquet]
  S --> SQL[SQL Server DEV]
  SQL --> PBI[Power BI Desktop]
  G[Git and GitHub] -. version controls .-> VS
```

This is the first complete environment to configure. TEST and PROD will be added after this flow is stable.

## Data flow

```mermaid
flowchart TD
  Sources[NYC TLC, zones, weather] --> Ingest[Python ingestion]
  Ingest --> Bronze[Bronze]
  Bronze --> Silver[Silver]
  Silver --> Stage[SQL staging]
  Stage --> Warehouse[Dimensional warehouse]
  Warehouse --> PowerBI[Power BI]
```

## Dimensional model

```mermaid
erDiagram
  FACT_TRIP }o--|| DIM_DATE : pickup_date
  FACT_TRIP }o--|| DIM_DATE : dropoff_date
  FACT_TRIP }o--|| DIM_TIME : pickup_time
  FACT_TRIP }o--|| DIM_TIME : dropoff_time
  FACT_TRIP }o--|| DIM_ZONE : pickup_zone
  FACT_TRIP }o--|| DIM_ZONE : dropoff_zone
  FACT_TRIP }o--|| DIM_VENDOR : vendor
  FACT_TRIP }o--|| DIM_PAYMENT_TYPE : payment
  FACT_TRIP }o--|| DIM_RATE_CODE : rate_code
```
