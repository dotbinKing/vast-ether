# M3 delivery report — v0.3.0-alpha.1

Milestone 3 adds isolation-first dynamic analysis. Samples run only inside an isolation boundary, driven by a host that never executes them. Each run needs explicit consent. Runs produce immutable traces that are saved in the project and can be replayed and compared.

## Implementation summary

| Area | Paths |
|---|---|
| Wire formats (`ve.trace/1`, `ve.agent/1`) | `crates/ve-runtime-protocol/src/lib.rs` |
| Agent (Linux ptrace, Windows Debug API, ETW, transports) | `crates/ve-runtime-agent/src/{lib,common,linux,windows,etw,main}.rs` |
| Providers, sessions, snapshots, typed errors | `crates/ve-runtime/src/provider.rs`, `providers/{local,container,external,hyperv}.rs` |
| Policy, consent, orchestration, live paging, replay, persistence | `crates/ve-runtime/src/{policy,runner,model}.rs` |
| Traces, audit, comparison, symbols | `crates/ve-runtime/src/{trace,audit,compare,symbols}.rs` |
| Services (23 `runtime.*` commands, settings, project I/O) | `crates/ve-services/src/{runtime,settings,commands,lib}.rs`, `crates/ve-module-api/src/events.rs` |
| Project schema 4 | `crates/ve-project/src/{schema,model,store}.rs` |
| UI | `apps/desktop/src/views/RuntimeViews.tsx` (Launcher, Consent, Policy, Timeline, Processes & Modules, Memory Map, Coverage, Trace Inspector), CFG overlay in `views/GraphViews.tsx`, `packages/module-sdk/src/contract.ts`, `packages/workspace/src/layout.ts` (layout v4) |
| Tooling and fixtures | `tooling/runtime/{build-qemu-guest.sh,make-test-image.sh,build-fixtures.sh,vm-runners/*}`, `tests/fixtures/runtime/` |
| Tests | `crates/ve-runtime/tests/runtime.rs`, `crates/ve-services/tests/m3_runtime.rs`, `apps/desktop/e2e/m3-runtime.spec.ts` |
| Docs | `docs/RUNTIME.md`, ADR 0010/0011, API, ARCHITECTURE, PROJECT_FORMAT, TESTING, DESIGN_SYSTEM, SECURITY, ROADMAP, CHANGELOG, README |

Also in this release, the default theme follows the logo palette: violet accent `#9D7BFF`, silver secondary `#C9C6DE`, violet-black surfaces. The light theme accent is aligned.

## Decisions

* Host/agent split (ADR 0010). There is no placeholder for the sample in any host command, and the sample is verified by hash in the guest.
* A generic TOML VM runner, so any hypervisor works without code. Hyper-V is a built-in runner that reaches the agent over `AF_HYPERV`, which keeps working with network adapters disconnected.
* `network = none` is verified by a canary probe from inside the boundary before launch, and the run fails closed.
* Consent is bound to a digest of the plan. Local debug is a separate provider that needs both a policy flag and a trusted-program acknowledgement.
* JSON-lines protocol with synchronous writes, so a slow host applies backpressure to the debuggee and nothing is silently lost. Budgets are counted in `gap` and `summary` events (ADR 0011).
* The terminal status is published only after the trace is sealed and teardown has finished.

## Commands and results

| Command | Result |
|---|---|
| `cargo test --workspace` | 180 passed, 0 failed |
| `cargo test -p ve-runtime --test runtime` | 13 passed (incl. QEMU VM run, Docker, all error paths) |
| `cargo test -p ve-services --test m3_runtime` | 2 passed (Docker) |
| `cargo clippy --workspace --all-targets -- -D warnings` | clean |
| `cargo clippy` desktop crate (`apps/desktop/src-tauri`) | clean |
| `RUSTC_BOOTSTRAP=1 cargo clippy -Zbuild-std --target x86_64-pc-windows-gnu -p ve-runtime-agent -p ve-runtime -- -D warnings` | clean |
| `cargo fmt --all -- --check` | clean |
| `pnpm -r test` | 24 passed |
| `tsc --noEmit` (desktop) | clean |
| `pnpm e2e` (Playwright, real core) | 6 passed (M1, M2 ×3, M3, settings) |

## Acceptance

| Requirement | Evidence |
|---|---|
| Execute a harmless sample in a VM | `vm_run_observe_stop_destroy`: QEMU guest boots a pristine initramfs, the agent answers over the serial channel, the network probe shows every canary unreachable, `rt_hello` completes, events and output are recorded, the session is destroyed and verified. |
| Capture and reopen traces | `m3_runtime.rs` saves the project and reopens it in a new core: same events, digest and coverage. E2E step 8 reopens from the UI (timeline source `trace`). |
| Map runtime coverage to static analysis | `runtime.coverage` maps covered block addresses onto analysed functions; E2E shows `classify` covered and highlighted in the CFG. |
| Prove no unapproved host execution | `nothing_runs_without_consent` (forged nonce, refused, missing trusted ack → marker file not created), `local_debug_is_refused_by_the_default_policy`, `isolated_providers_never_put_the_sample_on_a_host_command_line`, `docker_marker_never_lands_on_the_host`. |
| No external network under the default policy | `docker_run_has_no_network_and_is_torn_down` (probe and the sample's own `connect` both fail; exit code 0 means unreachable), VM run probe; `network_policy_violation_aborts_before_launch` shows the fail-closed path. |
| Error paths | timeout `TimedOut`, crash `Crashed` + `SIGSEGV` exception with fault address, cancellation `Cancelled` + teardown, missing VM `vm_not_found` (`NotFound`), insufficient privilege `insufficient_privilege` (unprivileged attach to init), collector failure `collector_failed` (container killed mid-run). |
| UI: launch, observe, stop, destroy | E2E `m3-runtime.spec.ts`, screenshots below. |

## UI steps and screenshots (`docs/screenshots/m3-*.png`)

1. Import `tests/fixtures/runtime/rt_hello` (Ctrl+O). The analysis completes.
2. Open **Session Launcher** and pick **Docker container**. The isolation badge and availability are shown. Enter stdin and click **Review & run…**.
3. The **consent dialog** shows the statement, warnings, policy and host commands. **Run in isolation** stays disabled until the approval box is ticked. → `m3-01-consent.png`
4. The **Event Timeline** shows live events, kind and text filters, Follow, counts and the source. → `m3-02-timeline.png`
5. **Coverage** lists covered functions. **Show in CFG** highlights executed blocks. → `m3-03-coverage-cfg.png`
6. **Processes & Modules** shows the recorded modules with hashes; **Environment** shows image, guest, limits, network probe, collectors and teardown. → `m3-04-environment.png`
7. In **Isolation Policy**, turn off auto-teardown. Import `rt_sleep` and run it. The **Memory Map** shows live regions. → `m3-05-memory-map.png`
8. Click **Stop** (status `stopped`), then **Destroy session** (toast "Session destroyed"). → `m3-06-stopped-destroyed.png`
9. In **Trace Inspector**, replay `rt_hello` with its recorded inputs (new consent), then compare the two runs. → `m3-07-compare.png`
10. Save, open a new project, reopen the saved one. Three runs are listed and the timeline reads from the trace. → `m3-08-reopened-trace.png`

## Limitations

* The **Windows agent, Hyper-V provider and ETW collector** are compiled and clippy-clean for `x86_64-pc-windows-gnu`, but were **not executed**: the development environment has no Windows host or VM. Wine could not run there.
* **VirtualBox:** only a configuration example is provided, not verified. QEMU (Linux guest, TCG) is the verified VM path.
* **Windows child processes:** only the debugged process itself is followed (`DEBUG_ONLY_THIS_PROCESS`); children appear only through ETW.
* **ETW:** header fields only.
* **Linux breakpoints:** a persistent breakpoint can miss hits from other threads while it is being stepped over.
* **Coverage:** breakpoint-based (one-shot); no sampling profiler.
* **Replay:** repeats inputs, environment and seed. It does not record and replay execution.
* **Agent channel:** not authenticated beyond its transport. Keep TCP endpoints on host-only networks.
* **Live inspection:** while running only; recorded runs show modules from events.

## Migration notes

* **Project schema 3 → 4:** new tables `runtime_runs`, `runtime_trace_chunks`, `runtime_audit`. Older files migrate in memory on open and are written as schema 4 on save; schema 1–3 files remain verifiable.
* **Settings:** new `runtime` section with defaults; existing settings files load unchanged.
* **Layout:** version 4 (runtime panels). Saved layouts from M2 fall back to the default layout once.
* **Default theme:** colours changed (same id `ve.obsidian`); custom themes are unaffected.
* **Commands:** the IPC contract grows from 57 to 80 commands; there is a new event `runtime.status`.

## Next-milestone contract (proposal, to align with `VAST_ETHER_MILESTONE_04.md`)

1. Run the Windows agent on a Hyper-V and a VirtualBox guest, with E2E against a Windows analysis image (MSVC fixtures, PDB symbols, ETW payload decoding via TDH).
2. Follow child processes on Windows (debug children or a job-object ETW link).
3. Authenticated agent channel (session key exchanged at session creation).
4. Lifter coverage at or above 99.5 %, SSA and data flow, jump-table recovery (carried over from the M2 proposal).
5. Inputs of 500 MB under 4 GB RAM; lazy trace chunk loading for very large traces.
