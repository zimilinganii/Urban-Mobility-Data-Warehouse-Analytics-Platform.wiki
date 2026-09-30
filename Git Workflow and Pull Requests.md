# Git Workflow and Pull Requests

Use `main` for stable releases, `develop` for integration, and feature branches such as `feature/data-ingestion` and `feature/star-schema`.

```text
Issue -> feature branch -> commits -> pull request -> CI checks
-> review -> develop -> release pull request -> main
```

Pull requests are quality gates: they explain the change, expose the diff, run checks, and create a reviewable engineering history.
