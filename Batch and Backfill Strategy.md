# Batch and Backfill Strategy

Develop with a small representative period, expand to approximately one year, investigate multiple years, run a controlled historical backfill, then process new months incrementally.

Required properties are year/month parameters, independent partition status, idempotent reruns, pipeline-run records, load-control checkpoints, and clear failure handling.

```text
python ingest.py --year 2009
python ingest.py --year 2024 --month 6
python ingest.py --start-year 2009 --end-year 2026
```

## Staged development plan

The full history should not be downloaded at the beginning. Build confidence gradually:

```text
One month
   ↓
One full year
   ↓
Multiple years
   ↓
Historical backfill from 2009 onward
   ↓
Monthly incremental processing
```

The first test period should be small enough to inspect manually, such as one month from 2009. It should prove that downloading, Bronze storage, Silver transformation, data-quality checks, SQL Server loading, and idempotent reruns work correctly.

## Storage planning

The same period may temporarily exist in several forms:

```text
Downloaded source -> Bronze Parquet -> Silver Parquet -> SQL Server warehouse
```

Therefore storage should be measured using the first real period before purchasing additional capacity. Keep Parquet compressed, download one partition at a time, remove temporary processing files after successful loads, and exclude runtime data from Git. Storage capacity can be increased when the full historical backfill is ready rather than before the pipeline has been validated.
