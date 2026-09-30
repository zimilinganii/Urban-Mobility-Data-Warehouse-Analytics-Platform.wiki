# Project Goals and Scope

## In scope

- Parameterised historical batch processing and monthly incremental loads.
- Bronze raw/source-aligned data and Silver validated canonical data.
- A Gold SQL Server dimensional warehouse and analytics views.
- Source profiling, schema evolution, validation, quarantine, audit, and restartability.
- Fact and dimension modelling: grain, keys, role-playing dimensions, and SCDs where justified.
- DEV, TEST, and PROD configuration and controlled promotion.
- Version-controlled migrations, automated tests, orchestration, CI/CD, and Power BI.

## Initial non-goals

Kafka, Kubernetes, Terraform, cloud deployment, Databricks, Snowflake, Flink, Data Mesh, Data Vault, and Spark unless a real engineering need emerges.

## Success criteria

1. A selected source period runs repeatably from source to warehouse.
2. Historical partitions can be rerun without duplicate loads.
3. Data-quality rules are evidence-based.
4. Warehouse grain, keys, relationships, and measures are documented.
5. Schema changes are promoted through migrations.
6. Power BI can answer agreed analytical questions.
