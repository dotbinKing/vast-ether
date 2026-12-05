# M7 gap assessment — Experiment framework, validation and benchmarking

Baseline: v0.6.1-alpha.1. Assessed 2026-11-30.

| Requirement | Existing | Missing | Dependencies |
|---|---|---|---|
| 7.1 Experiment model | Deterministic engines (symex step budgets, report digests), M5 validation campaigns with budgets, M6 content-addressed identity | Experiment/dataset/variant/run/metric/baseline schemas, environment fingerprints, plan with derived seeds | new crate `ve-experiment` |
| 7.2 Orchestration | Job manager (in-process), M3 isolated providers, M5 campaign loop | Queue with parallelism, retries with reason codes, quotas, resume, a separate worker process, remote/WSL workers | `ve-experiment::orchestrator`, `vether worker`, executors in `ve-services` |
| 7.3 Datasets and metrics | Labelled vuln fixtures (13 pairs + 9 new in 0.6.1), core samples, detector test harness | Dataset manifests with provenance, directory import with labels, CPU/memory measurement, missing ≠ zero, raw samples | `ve-foundation::process` (getrusage / Win32), datasets module |
| 7.4 Validation loops | M5 hypothesis → test → minimise → verify for findings | Detector-correctness loops with revisions and stopping rules, regression gates, differential analysis between versions/variants, artifact comparison | `ve-experiment::loops`, `analysis` |
| 7.5 Statistics and reporting | M5 reports (JSON/MD/HTML) | Distributions, CI, Welch test, weak-claim flags, manifests, CSV, Markdown with charts, portable bundles | `stats`, `report`, `bundle` |
| 7.6 UI | Docking workspace, charts only in graphs | Experiment Builder, Run Queue, Benchmark Dashboard, Comparative Metrics, Regression Explorer, Reproducibility Inspector | `apps/desktop` |
| User requirement: self-registered remotes, results exchange, later “buying results” | — | Remote registry with secret storage, worker and exchange protocols, reference servers, offer data + marketplace extension point | `remotes`, `secrets`, `ureq` (rustls) |
