# Batch and Backfill Strategy

Develop with approximately one year, expand to multiple years, run a controlled historical backfill, then process new months incrementally.

Required properties are year/month parameters, independent partition status, idempotent reruns, pipeline-run records, load-control checkpoints, and clear failure handling.

```text
python ingest.py --year 2009
python ingest.py --year 2024 --month 6
python ingest.py --start-year 2009 --end-year 2026
```
