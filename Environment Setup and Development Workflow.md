# Environment Setup and Development Workflow

## Purpose

This page records the local development configuration for the Urban Mobility Data Platform and explains the main setup decisions.

## Confirmed local tools

| Tool | Current version or role |
|---|---|
| Windows | Local development operating system |
| Python | 3.13.5 |
| Git for Windows | 2.53.0.windows.2 |
| Docker Desktop | 29.7.2 |
| SQL Server Developer Edition | Local warehouse database |
| SSMS | SQL Server management and inspection |
| Power BI Desktop | Analytics and semantic modelling |
| VS Code | Primary development environment |

## Decision: use a Python virtual environment

The project uses a `.venv` virtual environment created with Python:

```powershell
py -m venv .venv
```

### Why

- Keeps project packages separate from global Python.
- Makes dependencies reproducible.
- Reduces conflicts with other projects.
- Allows the project to record its requirements independently.

The virtual environment is not a virtual machine. It is an isolated package environment for this repository.

Activate it in PowerShell:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Deactivate it with:

```powershell
deactivate
```

## Initial Python packages

```powershell
python -m pip install --upgrade pip
pip install pandas pyarrow python-dotenv sqlalchemy pyodbc pytest ruff
pip freeze > requirements.txt
```

| Package | Responsibility |
|---|---|
| pandas | Data inspection and transformation |
| pyarrow | Parquet reading and writing |
| python-dotenv | Loading environment configuration |
| sqlalchemy | Database connection abstraction |
| pyodbc | SQL Server connectivity |
| pytest | Automated tests |
| ruff | Linting and code quality |

Start with these packages because they support the first ingestion, validation, Parquet, testing, and SQL Server tasks. Airflow, dbt, and other packages will be added when their implementation stages begin.

## Repository configuration files

```text
.env.example       # safe configuration template
.env.dev           # local values; never commit
.gitignore         # excludes secrets, environments, and runtime data
requirements.txt   # recorded Python dependencies
```

Example `.env.example`:

```env
APP_ENV=dev
SQL_SERVER_HOST=localhost
SQL_SERVER_PORT=1433
SQL_SERVER_DATABASE=UrbanMobilityDW_DEV
SQL_SERVER_SCHEMA=dw
SQL_SERVER_USERNAME=your_username
SQL_SERVER_PASSWORD=your_password
BRONZE_PATH=data/bronze
SILVER_PATH=data/silver
SAMPLE_DATA_PATH=data/sample
```

Actual passwords belong only in `.env.dev` or a future secret manager. They must never be committed to Git.

## Git exclusions

```gitignore
.venv/
__pycache__/
.pytest_cache/
.env
.env.*
!.env.example
data/bronze/
data/silver/
data/raw/
```

Runtime data is excluded because large source and processed files do not belong in Git history.

## Daily workflow

```text
Open repository in VS Code
        ↓
Activate .venv
        ↓
Work on one bounded feature
        ↓
Run tests and linting
        ↓
Inspect git status
        ↓
Commit the change
        ↓
Push or open a pull request
```

Verify setup with:

```powershell
python --version
python -c "import pandas, pyarrow, sqlalchemy, dotenv; print('Packages installed successfully')"
git status
docker ps
```

Python 3.13.5 is the current project version. If a required package later has a compatibility problem, Python 3.12 can be evaluated as a fallback. Do not change versions without recording the decision and regenerating `requirements.txt`.
