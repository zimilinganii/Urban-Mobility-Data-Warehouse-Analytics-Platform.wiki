# Environments and Migrations

Initially one SQL Server instance will contain:

```text
UrbanMobilityDW_DEV -> UrbanMobilityDW_TEST -> UrbanMobilityDW_PROD
```

Promote the same code and schema release through environments. Do not copy DEV data into PROD. Keep credentials and environment-specific settings outside application source.

Flyway will version schema changes, for example `V001__create_schemas.sql`, `V002__create_audit_tables.sql`, `V003__create_dimensions.sql`, and `V004__create_fact_trip.sql`. Production promotion should have an explicit approval gate.
