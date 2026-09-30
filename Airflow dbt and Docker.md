# Airflow dbt and Docker

## Airflow

Introduce Airflow after the underlying pipeline works manually. It will orchestrate discovery, download, Bronze, validation, Silver, data quality, SQL Server loading, dbt, warehouse tests, and audit updates.

## dbt

Use dbt for SQL model organisation, tests, lineage, and documentation where it adds value. Do not duplicate the same transformation in Python, T-SQL, and dbt without a clear reason.

## Docker

Introduce Docker incrementally for reproducible services. Learn images, containers, Compose, ports, volumes, networks, and environment variables before expanding the service topology.
