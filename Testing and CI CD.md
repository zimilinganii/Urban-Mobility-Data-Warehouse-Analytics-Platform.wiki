# Testing and CI CD

Test types include unit, integration, data quality, warehouse, migration, and end-to-end tests.

Pull requests should eventually run formatting/lint checks, pytest, migration validation, and applicable data/dbt tests.

```text
Merge/release -> DEV -> tests -> TEST -> integration tests -> approval -> PROD
```

GitHub Actions automates checks and promotion. Flyway remains responsible for migration execution and history.
