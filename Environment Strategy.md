# Environment Strategy

## Decision: implement DEV first

The project will configure one complete local DEV environment before building TEST and PROD.

```text
Python pipeline
    ↓
Local Bronze and Silver Parquet
    ↓
UrbanMobilityDW_DEV
    ↓
Power BI Desktop
```

### Why

- Keeps the first learning cycle manageable.
- Allows the whole path to be tested end to end.
- Avoids maintaining three incomplete environments.
- Makes debugging easier with a small dataset.
- Provides evidence before additional storage or infrastructure is needed.

## DEV

DEV uses the local SQL Server Developer Edition and the `UrbanMobilityDW_DEV` database. It is used for Python development, schema changes, Bronze/Silver processing, data-quality checks, migrations, and Power BI development.

The initial DEV dataset should be one small period, such as one month from 2009.

## TEST and PROD

TEST and PROD are planned environments, not immediate setup requirements:

```text
UrbanMobilityDW_DEV -> UrbanMobilityDW_TEST -> UrbanMobilityDW_PROD
```

Create TEST after the first pipeline and migrations work in DEV. Create PROD when the model, data-quality checks, promotion process, and historical backfill are stable.

## Configuration decision

The same Python code, SQL migrations, and tests should run in every environment. Only configuration, database target, credentials, and data volume should change.

```env
# DEV
APP_ENV=dev
SQL_SERVER_DATABASE=UrbanMobilityDW_DEV

# TEST
APP_ENV=test
SQL_SERVER_DATABASE=UrbanMobilityDW_TEST

# PROD
APP_ENV=prod
SQL_SERVER_DATABASE=UrbanMobilityDW_PROD
```

## Power BI alignment

```text
Power BI DEV  → UrbanMobilityDW_DEV
Power BI TEST → UrbanMobilityDW_TEST
Power BI PROD → UrbanMobilityDW_PROD
```

Report structure and measures should remain consistent. Only the connection target should change.

## Docker decision

Docker Desktop is installed, but it is not required for the first DEV setup. SQL Server Developer Edition will be used directly while the basic pipeline is learned and validated. Docker can be introduced later for reproducible supporting services or isolated environments.
