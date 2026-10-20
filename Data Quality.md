# Data Quality

Quality dimensions are completeness, validity, consistency, uniqueness, accuracy where verifiable, timeliness, and referential integrity.

Profile first, propose a rule with evidence, implement it, count accepted/rejected rows, quarantine rejected records, and review false positives. Candidate rules such as invalid locations, negative distance, invalid timestamps, missing pickup dates, and duplicates remain hypotheses until profiling supports them.

Planned audit entities include `audit.PipelineRun`, `audit.LoadControl`, and `audit.RejectedRecord`.

## Observed January 2009 findings

The first profiled file contains 14,092,413 rows and 18 columns. These results apply only to this January 2009 partition. They are observations, not universal rules and not yet final rejection rules:

| Finding | Observation | Proposed response |
|---|---:|---|
| Full-row duplicates | 31 | Investigate whether they are true duplicate trips; do not remove automatically |
| Missing `Rate_Code` | 100% | Keep nullable and document unavailable source field |
| Missing `mta_tax` | 100% | Keep nullable and document unavailable source field |
| Missing `store_and_forward` | 99.99% | Keep nullable; investigate source definition |
| Negative durations | 175,082 | Quarantine or flag after investigating timestamp errors and source behaviour |
| Zero-minute trips | 84,667 | Profile distance and fare before deciding whether they are invalid |
| Zero distances | 115,926 | Preserve initially; investigate stationary, short, or invalid trips |
| Invalid coordinates | 4 pickup/drop-off longitude values and 3 latitude values | Quarantine or null only the invalid coordinate fields after inspection |
| Payment labels | Mixed `CASH`/`Cash` and `CREDIT`/`Credit` | Standardise casing in Silver while retaining the original value |

## Recommended discrepancy handling

Do not silently delete records. Use a quarantine or quality-status approach:

```text
Bronze source record
        ↓
Silver validation
        ├── accepted record
        └── rejected/quarantined record with reason
```

Negative durations are the highest-priority issue because they affect trip duration analysis. Inspect the affected rows, compare pickup and drop-off values, and record the final rule. Exact duplicates also require investigation before deduplication because a repeated row may be a source duplicate or a legitimate repeated event.

The complete findings and field-level decisions are recorded in [[Source to Target Mapping]] and [[Schema Evolution]].

## Cross-period validation requirement

Before implementing a rule in the shared pipeline, compare the same check across additional partitions. A finding should be classified as one of the following:

- Source-period specific: applies only to a known historical file or range.
- Source-wide: observed consistently across the relevant source.
- Transformation rule: introduced by this project for a documented analytical reason.
- Unresolved: requires more investigation before action.

The next profiling comparison should include one newer TLC period so schema and data-quality differences are visible before the Silver schema is finalised.
