# Repository Structure and Naming Conventions

## Purpose

This page records the initial repository layout and naming rules for the Urban Mobility Data Platform. The structure is intentionally small enough to create now and clear enough to expand as implementation begins.

The repository should contain the code and engineering artefacts needed by the current stage. Future tools such as Airflow, dbt, Docker, and dashboard files should be added when their implementation starts rather than created as empty folders in advance.

## Initial repository layout

```text
Urban-Mobility-Data-Warehouse-Analytics-Platform/
│
├── .github/
│   └── workflows/
├── src/
│   └── urban_mobility/
│       ├── __init__.py
│       ├── ingestion/
│       ├── validation/
│       ├── transformation/
│       ├── loading/
│       └── utils/
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
├── data/
│   └── sample/
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── views/
├── docs/
│   ├── decisions/
│   └── diagrams/
├── .env.example
├── .gitignore
├── pyproject.toml
└── README.md
```

## Folder responsibilities

| Folder | Responsibility |
|---|---|
| `.github/workflows/` | CI workflow files when automation begins |
| `src/urban_mobility/ingestion/` | Downloading, discovering, and reading source files/APIs |
| `src/urban_mobility/validation/` | Schema checks and data-quality validation |
| `src/urban_mobility/transformation/` | Canonical Silver transformations and derived fields |
| `src/urban_mobility/loading/` | Loading validated data into SQL Server |
| `src/urban_mobility/utils/` | Shared configuration, logging, paths, and metadata utilities |
| `tests/unit/` | Tests for isolated Python functions |
| `tests/integration/` | Tests involving files, databases, or multiple components |
| `tests/fixtures/` | Small safe test inputs; never production-sized source data |
| `data/sample/` | Tiny developer examples only; raw historical data stays out of Git |
| `database/migrations/` | Versioned Flyway SQL migrations |
| `database/seeds/` | Small reference-data seed scripts where needed |
| `database/views/` | Curated SQL Server views when introduced |
| `docs/decisions/` | Local ADRs if desired; the GitHub Wiki remains the main narrative documentation |
| `docs/diagrams/` | Editable diagram source or exported project-specific diagrams |

## Folders to add later

```text
airflow/dags/       # when Airflow orchestration begins
dbt/models/         # when dbt transformations are justified
docker/             # when services are containerised
dashboard/          # when Power BI artefacts are managed in Git
data/bronze/        # local/ignored runtime output
data/silver/        # local/ignored runtime output
```

Runtime data folders should normally be excluded from version control.

## Folder naming convention

- Use lowercase `snake_case` for Python package folders: `urban_mobility`, `data_quality`.
- Use lowercase nouns for general repository folders: `database`, `tests`, `fixtures`.
- Use lowercase tool names: `airflow`, `dbt`, `docker`.
- Use plural names for collections: `tests`, `migrations`, `fixtures`, `views`.
- Avoid spaces, uppercase letters, and unexplained abbreviations.
- Add a folder only when it has a clear responsibility.

## File naming convention

### Python

Use lowercase `snake_case`:

```text
source_discovery.py
download_tlc_data.py
validate_schema.py
normalise_trip_records.py
load_fact_trip.py
```

Use `test_` as the prefix for test modules:

```text
test_source_discovery.py
test_validate_schema.py
```

### SQL migrations

Use Flyway versioned names:

```text
V001__create_schemas.sql
V002__create_audit_tables.sql
V003__create_dimensions.sql
V004__create_fact_trip.sql
```

Use an increasing number, two underscores after the version, and a short lowercase `snake_case` description. Never rename an applied migration; create a new migration for the next change.

### SQL objects

- Schemas: `staging`, `dw`, `analytics`, and `audit`.
- Tables: current recommendation is `FactTrip` and `DimDate`.
- Columns: current recommendation is `TripKey`, `PickupDateKey`, and `TotalAmount`.
- Views: use descriptive names such as `TripDailySummary`.

### Documentation and configuration

- GitHub Wiki pages: Title Case words separated by spaces.
- Configuration: `.env.example`, `config.example.yaml`, or `settings.example.json`; never commit secrets.
- Diagram sources: `data-flow.mmd` or `dimensional-model.drawio`.

## Initial structural decision

Begin with the minimal structure above. Create branches and future folders when a bounded feature starts. The first branch should focus on project setup; the next likely branch should focus on source profiling.
