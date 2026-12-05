# Experiments, benchmarks and remotes (M7)

VAST ETHER measures its own techniques reproducibly. An **experiment** runs one or more **variants**, such as two exploration strategies or two detector configurations, on a **dataset**. Every (variant, item) pair runs `repetitions` times. Runs execute in **worker processes**, either on this machine or on machines you register yourself. Every run stores its raw metrics, the result digest and the environment it ran in.

| Piece | Where |
|---|---|
| Model, store, orchestrator, statistics, reports, bundles, loops | `crates/ve-experiment` |
| Tasks, executors, datasets, remotes, `experiment.*` / `dataset.*` / `remote.*` / `exchange.*` commands | `crates/ve-services/src/experiments` |
| Worker process, remote worker server, reference exchange | `vether worker`, `vether worker-serve`, `vether exchange-serve` (`crates/ve-cli`) |
| Built-in datasets | `benchmarks/*.json` (installed to `<install>\benchmarks`) |
| UI | Experiment Builder, Run Queue, Benchmark Dashboard, Comparative Metrics, Regression Explorer, Reproducibility Inspector, Remotes |
| Storage | `config_dir/experiments.db` (SQLite), `config_dir/remotes.json`, `config_dir/secrets.json` |

## Model (`ve.experiment/1`)

| Schema | Content |
|---|---|
| `ExperimentDefinition` | `name`, `hypothesis` (a falsifiable statement), `dataset`, `variants`, `repetitions`, `seed`, `budget`, `gates`, `baseline_variant`, `stopping`, `parent` (revision), `notes` |
| `Dataset` / `DatasetItem` | items with `sha256`, `size`, `expected` (ground truth), `pair_of` (older version), `tags`; the dataset carries a `provenance` (`source`, `license`, `url`, `version`, `imported_at`) |
| `Variant` | `task` (`analyze`, `detect`, `explore`, `decompile`, `differential`) and `params` |
| `Budget` | `wall_ms`, `memory_mb` per run; `max_parallel`, `max_attempts`, `max_runs` and `total_wall_ms` per execution |
| `Gate` | `metric` on a `variant`, `le` / `ge` a threshold, or `not_worse_than_baseline` by a relative tolerance |
| `RunRecord` | status, attempts, reason code, retry history, worker, environment fingerprint, result digest and metrics (each a `Sample {value, unit, missing}`) |
| `Environment` | version, build revision, plugins, OS and version, architecture, CPU, cores, RAM, worker, image and solver version; fingerprinted |

**Identity and immutability.** The experiment id is the SHA-256 of everything that influences results. The dataset enters by digest, which covers item hashes and labels but not paths. Changing anything creates a new definition; a revision links to the old one through `parent`.

**Determinism.** Runs are planned variant by variant, then item by item, then repetition by repetition. Run seeds are derived as `sha256("{master}:{variant}:{item}:{rep}")[0..8]`. Step-budgeted exploration and every static task are deterministic, and the repetitions confirm it through identical result digests. Wall-clock, CPU time, memory and solver timeouts are not deterministic. They are reported as distributions, and the reproducibility manifest lists them under `nondeterminism`.

**Missing is not zero.** A metric that was not measured has `value: null` and a `missing` reason. Examples: in-process execution has no resource metrics, and an item without labels has no TP/FN/FP. Summaries count such runs as `missing`. CSV cells stay empty, and charts say “not measured”.

## Orchestration

* **Control plane.** The orchestrator in the application process keeps the queue, applies `max_parallel`, retries, quotas and cancellation, and writes every state change to SQLite in a transaction. It never opens a sample itself.
* **Worker processes.** `vether worker` reads one `ve.worker/1` request on stdin and writes one reply on stdout. Each run gets its own process:
  * The process sets an OS memory limit for budgets of at least 256 MB: `RLIMIT_DATA` on Linux, a Job Object with `JOB_OBJECT_LIMIT_PROCESS_MEMORY` on Windows.
  * It measures its CPU time and peak memory.
  * Inside, it uses a fresh in-memory core with the same code paths as the desktop.
  * Dataset files are parsed, never executed. Dynamic analysis still goes through the isolated providers of M3.
* **Retries.** Attempts are retried only for retryable reasons: `timeout`, `worker_crash`, `worker_unavailable` and `interrupted`. Every retry is recorded as attempt, reason and message. `task_error`, `invalid_input`, `missing_input` and `memory_limit` are final.
* **Quotas.**
  * `max_runs` and `total_wall_ms` stop an execution; the remaining runs are marked `skipped` with `quota_exceeded`.
  * The per-run memory budget is enforced by the OS where possible, and always on the reported peak (`memory_limit`).
* **Dataset provenance.** Before a run, each input is checked against its recorded SHA-256. A changed or missing file fails the run with `missing_input`; it is never replaced silently.
* **Cancellation and resume.**
  * *Cancel* kills running workers; queued runs become `cancelled`.
  * If the application stops during an execution, the next start marks its runs `interrupted`. *Resume* requeues them in plan order.
* **Executors.**
  * `process` is the default when `vether` is installed next to the application.
  * `in_process` is a fallback without isolation; its resource metrics are marked as not measured.
  * `command:<name>` and `remote:<name>` are user-registered remotes (see below).

### Metrics per task

| Task | Metrics |
|---|---|
| all | `wall_ms`, `analysis_ms`; with worker processes also `cpu_ms`, `peak_memory_mb` |
| `analyze` | `functions`, `instructions`, `blocks`, `ir_coverage` |
| `detect` | `findings`, `functions_scanned`, `detect_ms`, and against `expected`: `tp`, `fn`, `fp`, `positive`. The results also give recall, precision and the false-positive rate on negatives. |
| `explore` | `steps`, `states_created`, `forks`, `merges`, `states_pruned`, `completed_paths`, `instructions_executed`, `coverage_blocks`, `solver_queries`, `solver_calls`, `solver_unknown`, `solver_timeouts`, `solver_ms`, `findings`, `complete`, `explore_ms` |
| `decompile` | `decompiled`, `decompile_failed`, `pseudocode_lines`, `decompile_warnings`, `decompile_ms` |
| `differential` | `functions_added` / `removed` / `changed` / `unchanged`; with `findings: true` also `findings_fixed` and `findings_introduced` |

Ground truth for `detect`:
* `{"classes": ["stack_overflow"], "function": "greet"}` labels a defect by class; `{"cwes": [121]}` labels it by CWE.
* An empty list marks a negative sample, such as a fixed build. On a negative sample, every finding in the labelled function counts as a false positive.

## Statistics

For every (variant, metric) pair the results report:
* `n`, `missing`, `mean`, `std`, `median`, quartiles, `min` and `max`
* the coefficient of variation
* a 95 % confidence interval (Student t)
* the raw samples

Variants are compared with the baseline variant using Welch's t-test (`p`) and Cohen's d. Comparisons are flagged as **weak** when:
* there are fewer than 3 samples
* measurements are missing
* the CV is above 20 %
* p > 0.05
* the confidence intervals overlap

Two executions, for example the same benchmark run twice, are compared metric by metric. The comparison also checks result digests per (variant, item, repetition) and the environment field by field.

## Validation loops and regression gates

*Hypothesis → test → observation → revision.* After an execution you record an observation and a revised definition (`experiment.revise`). The revision becomes a new immutable definition with `parent`, and the loop history is kept per experiment chain. The stopping rule (`max_iterations`, `stop_when_gates_pass`) is fixed in the definition. The programmatic loop (`ve_experiment::loops::run_loop`) never modifies code or detectors; it only runs caller-supplied revisions.

Gates turn results into pass/fail checks:
* `le` / `ge` compare against a threshold.
* `not_worse_than_baseline` compares against the stored baseline of the experiment name (`experiment.baseline`), or the baseline variant of the same execution.

## Reports and bundles

* `experiment.report` produces several formats:
  * `md`: Markdown with tables, detector quality, gates, reproducibility, environments and SVG charts with CI whiskers
  * `csv`: raw samples, with empty cells for missing values
  * `json`: manifest and results
  * `manifest`: the reproducibility manifest, with definition, dataset digest and provenance, item hashes, environments, the seed derivation and known nondeterminism
* `experiment.export` writes a **bundle** (`ve.experiment-bundle/1`, `.vexp`). It is one gzip-compressed JSON document containing:
  * the definition, runs and outputs, environments, CSV, report and manifest
  * optionally the dataset files, base64-encoded
  * a SHA-256 over the payload
* `experiment.import` first verifies the schema, the checksum and that the definition id matches. It then stores embedded files under `config_dir/experiment-inputs/<sha256>` and imports the execution, so it can be inspected. It reports whether the experiment can be rerun on this machine.

## Remotes (user-registered)

Nothing is preconfigured. You add remotes in **Remotes**, or with `remote.add`:

| Kind | Transport | Example |
|---|---|---|
| worker | HTTP(S) | `vether worker-serve --listen 0.0.0.0:7480 --token …` on a lab machine |
| worker | command | `wsl -d Ubuntu -- /opt/vether/vether worker`, `ssh lab-1 vether worker`, `docker run -i … vether worker` |
| exchange | HTTP(S) | `vether exchange-serve --listen 0.0.0.0:7490 --token … --dir D:\exchange` |

* **Tokens.** Tokens are stored with DPAPI for the current Windows user, or in a file only the owner can read (`0600`) elsewhere. They are never returned to the UI; commands report only `has_token`.
* **Sending data.** Command workers can send the item content inline, which is needed when there are no shared paths. Remote HTTP workers always receive the content inline, up to 64 MiB.
* **TLS.** The reference servers speak plain HTTP and are meant to sit behind a TLS reverse proxy or an SSH tunnel when they are reachable from other machines.
* **Remote isolation.** On the server, `worker-serve` runs every task in its own `vether worker` process.

### Worker protocol (`ve.worker/1`)

* `GET /v1/info` returns `{schema, kind: "worker", version, tasks, max_parallel, busy}`.
* `POST /v1/run` takes a `TaskRequest` with `content_b64` and a bearer token. It returns `{ok: TaskOutput}` or `{error: {reason, message}}`.
* HTTP 503 means all slots are busy; the client retries with `worker_unavailable`.
* A command worker speaks the same JSON on stdin/stdout. `<command without "worker"> info` is used as a connectivity probe.

### Exchange protocol (`ve.exchange/1`)

| Endpoint | Meaning |
|---|---|
| `GET /v1/info` | `{kind: "exchange", capabilities, marketplace}` |
| `POST /v1/submissions` | `{title, description, execution_id, sha256, bytes, offer?, bundle_b64}`. The server verifies the bundle before storing it and returns the metadata with `id`. |
| `GET /v1/submissions` | list of metadata |
| `GET /v1/submissions/{id}` | `{meta, bundle_b64}` |
| `POST /v1/submissions/{id}/purchase`, `…/offers` | **reserved** for the marketplace; the reference server answers `501 not_implemented` |

### Buying results later (extension point)

The marketplace is **not implemented**. These parts are in place so it can be added without changing existing data or protocols:

* Submissions can carry an `Offer`: `amount_minor` in the smallest currency unit, `currency`, `license`, `terms_url`. The client validates offers, stores them with the submission and shows them in the exchange browser.
* An exchange announces `marketplace: true` and the `offers` / `purchase` capabilities in `/v1/info`. The UI marks such remotes.
* `ve_services::experiments::remotes::Marketplace` is the trait to implement: `quote(remote, submission)` and `purchase(remote, submission, offer)`. With it come two commands, `exchange.quote` and `exchange.purchase`, which call the reserved endpoints. Payment itself, through the provider's own page, belongs on the exchange server, not in the desktop client.

## Commands

See [API.md](API.md#experiments-datasets-remotes-and-exchanges-m7).

## Limitations

* **Resource metrics.** These come from the worker's own process. Peak memory on Windows is the peak working set; on Linux it is `ru_maxrss`.
* **Not built in:** Windows worker containers and Hyper-V workers. Use a command worker, for example `vmrun`, a WSL distribution or SSH into a VM.
* **Public benchmark suites** (for example Juliet) are not bundled, for licensing reasons. Import them with *Import a directory*, which labels from `labels.json`, sidecar files or `CWE<n>` in file names, and record their licence.
* **No scheduling across several remote workers at once.** An execution uses one executor, and its parallelism applies to that executor.
* **No TLS** in the reference servers.
