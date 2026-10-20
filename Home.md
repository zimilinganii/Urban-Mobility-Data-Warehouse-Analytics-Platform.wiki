# Urban Mobility Data Platform

## Project aim

Build a production-style data platform using real NYC Taxi & Limousine Commission trip data. The platform will demonstrate ingestion, historical backfills, incremental processing, Bronze/Silver/Gold layers, data quality, SQL Server dimensional modelling, DEV/TEST/PROD promotion, database migrations, orchestration, testing, CI/CD, and Power BI analytics.

## Current status

Planning and early repository setup. The first implementation focus is source profiling and dimensional modelling. The initial warehouse model is a hypothesis until real source data has been investigated.

## Navigation

- [[Project Goals and Scope]]
- [[Architecture]]
- [[Data Sources]]
- [[Source to Target Mapping]]
- [[Data Layers]]
- [[Data Modelling]]
- [[Batch and Backfill Strategy]]
- [[Data Quality]]
- [[Schema Evolution]]
- [[Environments and Migrations]]
- [[Environment Setup and Development Workflow]]
- [[Environment Strategy]]
- [[Git Workflow and Pull Requests]]
- [[Testing and CI CD]]
- [[Airflow dbt and Docker]]
- [[Power BI]]
- [[Diagrams]]
- [[Architecture Decision Records]]
- [[Issues Failures and Lessons]]

## Working principles

- Profile real data before defining validation rules.
- Preserve source-aligned Bronze data.
- Make processing parameterised, idempotent, and restartable.
- Build in bounded feature-sized tasks.
- Promote code and schema releases, not DEV data.
- Document decisions, failures, and lessons as the design evolves.
