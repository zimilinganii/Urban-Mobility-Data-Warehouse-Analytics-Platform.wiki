# Data Quality

Quality dimensions are completeness, validity, consistency, uniqueness, accuracy where verifiable, timeliness, and referential integrity.

Profile first, propose a rule with evidence, implement it, count accepted/rejected rows, quarantine rejected records, and review false positives. Candidate rules such as invalid locations, negative distance, invalid timestamps, missing pickup dates, and duplicates remain hypotheses until profiling supports them.

Planned audit entities include `audit.PipelineRun`, `audit.LoadControl`, and `audit.RejectedRecord`.
