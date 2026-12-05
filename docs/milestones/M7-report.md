# M7 report — Experiment framework, validation and benchmarking (v0.7.0-alpha.1)

## Implementation summary

| Area | Paths |
|---|---|
| Schemas, identity, plan, seeds, environment | `crates/ve-experiment/src/model.rs` |
| SQLite repository, interruption/resume | `crates/ve-experiment/src/store.rs` |
| Control plane (queue, parallelism, retries, quotas, provenance check, cancellation) | `crates/ve-experiment/src/orchestrator.rs` |
| Statistics (CI, Welch, Cohen's d, weak flags) | `crates/ve-experiment/src/stats.rs` |
| Results, gates, reproducibility, execution comparison, artifact diff, detector rates | `crates/ve-experiment/src/analysis.rs` |
| Reports (manifest, CSV, Markdown + SVG) and bundles | `crates/ve-experiment/src/report.rs`, `bundle.rs` |
| Validation loops | `crates/ve-experiment/src/loops.rs` |
| Tasks (analyze, detect, explore, decompile, differential) | `crates/ve-services/src/experiments/tasks.rs` |
| Executors (process, command, remote HTTP, in-process), worker protocol | `crates/ve-services/src/experiments/executors.rs` |
| Datasets (built-in manifests, directory import) | `crates/ve-services/src/experiments/datasets.rs`, `benchmarks/*.json` |
| Remotes, exchange, offer / marketplace extension point; secrets (DPAPI) | `crates/ve-services/src/experiments/remotes.rs`, `crates/ve-services/src/secrets.rs` |
| 31 commands + `experiment.progress` | `crates/ve-services/src/experiments/mod.rs`, `ve-module-api/src/events.rs`, `module-sdk/src/contract.ts` |
| Resource usage and memory limits | `crates/ve-foundation/src/process.rs` |
| Worker, remote worker server, reference exchange | `crates/ve-cli/src/{main,http,remote}.rs` |
| UI | `apps/desktop/src/views/ExperimentViews.tsx` (7 panels), layout 10 |
| Installer | worker (`vether.exe`) and `benchmarks\` section |

## Decisions and trade-offs

- **Tasks reuse the product.** A worker runs a fresh in-memory `Services` instance and drives it through the normal commands. Measurements reflect the real analysis paths, and new capabilities become measurable without a second implementation. The cost is that every run pays for start-up and import (≈ 10–30 ms for small files).
- **One process per run.** Isolation, crash containment, the memory limit and per-run resource measurement come almost for free. The overhead is accepted; the in-process executor exists only as a fallback and marks its resource metrics as not measured.
- **SQLite for the control plane.** Every state change is a transaction. A crash leaves `running` rows that the next start turns into `interrupted`, so a resume continues in plan order.
- **Remotes are data, not code.** Workers and exchanges are entries the user adds (URL or command, token). One protocol covers HTTP and stdin/stdout, so WSL, SSH, containers and VMs need no special code.
- **Marketplace as an extension point.** Offers are modelled (integer minor units, currency, licence, terms), stored and displayed, and the server endpoints and the `Marketplace` trait are reserved. No payment logic is shipped and nothing claims it works: the reference exchange answers `501`.
- **Missing ≠ zero** throughout: in samples, CSV, charts and summaries. Failed runs count as missing measurements instead of disappearing.

## Commands and results (2026-11-30, Linux container)

| Command | Result |
|---|---|
| `cargo test -p ve-experiment` | 7 passed (2 unit, 5 integration: retries + aggregation, task errors + provenance, cancellation + quota + resume, bundle round trip + tamper, validation loop) |
| `cargo test -p ve-cli --test m7_experiments` | 1 passed in 18 s (acceptance, below) |
| `cargo test --workspace` | all pass (with Docker) |
| `cargo clippy --workspace --all-targets -D warnings`; Windows cross-clippy of ve-foundation, ve-services, ve-cli | clean |
| `pnpm typecheck`, `pnpm test` | clean, 24 unit tests |
| `npx playwright test` | 15 passed |
| `npx playwright test e2e/m7-experiments.spec.ts` | 1 passed |

### Acceptance (`crates/ve-cli/tests/m7_experiments.rs`, real `vether worker` processes)

1. **Same benchmark twice.** The analysis benchmark runs on 8 core samples × 3 repetitions, twice.
   - `analysis_ms` has a standard deviation above 0, and `peak_memory_mb` and `cpu_ms` are measured by the worker.
   - Results are identical in 8/8 groups and 24/24 runs between the two executions; the environments are identical. The Welch p-value is reported.
   - A baseline is set and the gate evaluated against it. The Markdown report has charts, and the CSV has 24 rows.
2. **Two exploration strategies under equal budgets.** DFS and BFS explore `checksum`, 150 steps each, 3 repetitions.
   - Every run persists its raw metrics (steps ≤ 150, states, coverage, solver queries, pruned states, time).
   - There is a comparison against the baseline, and results are identical across repetitions.
3. **Detector accuracy.** 54 labelled items (27 defects, 27 fixed builds, ELF and PE): recall 100 %, 0 false positives, gates pass.
4. **Differential.** `v_stack` → `v_stack_fixed`: one finding fixed, none introduced.
5. **Crash recovery.** A worker that aborts is retried once, then fails with `worker_crash` and the retry is recorded. A 1 MB memory budget fails with `memory_limit`.
6. **Cancellation.** A running execution ends `cancelled`, and no run is left queued or running.
7. **Bundle across machines.** The export includes the inputs. A second instance imports it (`rerunnable: true`), shows the same summaries and reruns it: 24/24 identical results.
8. **Remotes.**
   - A remote worker (`vether worker-serve`) is added with a token. `remote.test` succeeds and the runs execute on `remote:lab worker`. A wrong token gives `worker_unavailable` after retries.
   - An exchange (`vether exchange-serve`) is added. Publishing with an offer, listing, and fetching into a third instance (24 runs) all work.
   - A purchase is answered with `501`.

## UI verification

`e2e/m7-experiments.spec.ts` walks the full workflow:
1. Load `ve-core-samples` in the Experiment Builder, choose *Analysis benchmark*, set 2 repetitions and 4 parallel runs, then *Create & run*.
2. The Run Queue reaches `finished` and every run has `succeeded`; the first execution is set as the baseline.
3. Dashboard: KPIs (runs, 100 % reproducible, gates, environments) and charts with CI and samples.
4. Reproducibility Inspector: seed, environment and metrics of a run.
5. A second execution, then execution vs. execution in Comparative Metrics: 16 identical results.
6. Regression Explorer: trend over 2 executions, gates pass.
7. Remotes: add a worker with a token; *Test* reports it unreachable; remove it.

Screenshots: `target/e2e-screenshots/m7-*.png`.

## Limitations

- **Resource metrics.** They come from the worker's own process: peak working set on Windows, `ru_maxrss` on Linux. The in-process executor does not measure them.
- **Windows memory limit.** It is a Job Object limit on committed memory; it is enforced on Windows but was verified here only by cross-compilation.
- **One executor per execution.** There is no scheduling across several remote workers at once.
- **No TLS in the reference servers.** Use a reverse proxy or an SSH tunnel.
- **No public benchmark suites bundled** (licensing); import them with recorded provenance.
- **The marketplace is not implemented.** Only the data model, the protocol reservation and the trait exist.

## Migration notes

- New files appear in the configuration directory: `experiments.db`, `remotes.json`, `secrets.json` (and `experiment-inputs\` for imported bundles).
- Projects (`.vether`, schema 6) and the knowledge graph are unchanged.
- Layout version 10 resets saved layouts once.
- Install the *Command-line tool and experiment worker* component (selected by default). Without it, experiments run in-process.

## Contract for the next milestone (M8)

- **Plugins as tasks.** Plugins can contribute experiment tasks through the out-of-process protocol: the same request/reply shape as `ve.worker/1`, with capability-checked access to dataset items only.
- **Reports.** Reports and bundles are the interchange format for M8 project bundles and reporting. The experiment manifest is the template for reproducibility metadata.
- **Remotes and secrets** are the basis for enterprise policy (allowed remotes, required TLS) and audit logging.
- **The marketplace** is added by implementing `Marketplace` and the reserved exchange endpoints, without schema changes.
