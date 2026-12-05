# M4 delivery report — v0.4.0-alpha.1

Milestone 4 adds an analysis substrate on top of `ve.ir/1` and three research engines: bounded symbolic execution, concolic execution and taint/dataflow. Every engine decision is visible and explained. Pruning comes with a reason and a completeness flag, and solver `unknown`/`timeout` are kept apart from `unsat`. Every fact carries a precision label. Nothing is executed on the host. Concrete behaviour comes only from sealed M3 runs inside an isolation boundary.

Also in this release, the application icon (`vast_icon.png`) is used for the Tauri window and taskbar icons (all sizes regenerated), the favicon and the title-bar logo. The other logos are reserved for the website and repository.

## Implementation summary

| Area | Paths |
|---|---|
| 4.1 Substrate: CFG over IR, dominators/frontiers, SSA, liveness, reaching definitions, abstract interpretation + alias interface, summaries, precision labels | `crates/ve-dataflow/src/{lib,ssa,flow,absint,summary}.rs` |
| 4.4 Taint (sources, sinks, sanitizers, memory propagation) | `crates/ve-dataflow/src/taint.rs` |
| Symbolic expressions, simplifier, evaluator | `crates/ve-symex/src/expr.rs` |
| SMT-LIB2 backends, solver front-end, metrics | `crates/ve-symex/src/smt.rs` |
| Symbolic state (registers, byte memory, path predicate with provenance) | `crates/ve-symex/src/state.rs` |
| 4.2/4.3 Explorer: strategies, budgets, pruning, subsumption, merging, assumptions, call models, checkpoints, digest | `crates/ve-symex/src/engine.rs`, `assume.rs` |
| Concolic search, trace correlation, assumption counterexamples | `crates/ve-symex/src/concolic.rs` |
| Binary adapter | `crates/ve-symex/src/program.rs` |
| Concrete trace import (GPRs at user breakpoints) | `crates/ve-runtime-protocol/src/lib.rs`, `crates/ve-runtime-agent/src/{linux,windows}.rs` |
| Services: 17 `research.*` commands, worker threads, records, solver setting | `crates/ve-services/src/{research,settings,commands,lib}.rs`, `crates/ve-module-api/src/events.rs` |
| Project schema 5 (`research_records`) | `crates/ve-project/src/{schema,model,store}.rs` |
| 4.5 UI | `apps/desktop/src/views/ResearchViews.tsx` (Symbolic Explorer, Path Tree, State & Constraints, Solver Metrics, Strategy Comparison, Taint Flow, SSA & Dataflow, Concolic), `packages/module-sdk/src/contract.ts`, `packages/workspace/src/layout.ts` (layout v5), `packages/graph-ui/src/GraphCanvas.tsx` (node subtitles), palette/activity bar |
| Icon | `apps/desktop/src-tauri/app-icon.png`, `src-tauri/icons/*`, `public/{favicon,vast-ether-icon}.png`, `src/shell/Chrome.tsx` |
| Fixtures | `tests/fixtures/research/{src/research.c,build.sh,research-elf,research-pe.exe,SHA256SUMS}` |
| Tests | `crates/ve-dataflow` (unit), `crates/ve-symex/src/*` (unit), `crates/ve-symex/tests/research.rs`, `crates/ve-services/tests/m4_research.rs`, `apps/desktop/e2e/m4-research.spec.ts` |
| Docs | `docs/RESEARCH.md`, ADR 0012/0013, API, ARCHITECTURE, PROJECT_FORMAT, TESTING, ROADMAP, CHANGELOG, README |

## Decisions

* **Own engine on `ve.ir/1`** (ADR 0012). It reuses the lifter, the IR text renderer and the evaluator, has no second IR, and labels every approximation per state. Solvers are external SMT-LIB2 processes (z3 by default), behind the `SmtBackend` trait, and nothing is linked in. Without a solver every non-trivial query is reported as `unknown`.
* **Explicit outcomes:** `sat`/`unsat`/`unknown`/`timeout`/`error` are distinct everywhere. Only `sat`/`unsat` are cached. `unknown`/`timeout` prune with their own reason, or keep the state when `keep_on_unknown` is set; they are never treated as `unsat`.
* **Completeness:** every prune reason knows whether it can hide feasible behaviour. The report lists the completeness boundaries, and `complete` is true only without them.
* **Memory model:** byte-granular, with `ite` chains for symbolic addresses. Same-base/different-offset addresses never alias. Symbolic pointers are assumed disjoint from the explored stack (region separation, recorded on every state).
* **Reproducibility:** deterministic containers and a seeded xorshift for `random`. The report digest excludes wall-clock fields and the solver version. Equal-budget comparisons use step budgets.
* **Checkpoints and records** (ADR 0013): the complete explorer state as JSON, restorable in a new session. Research records are stored in project schema 5. Responses turn integers above 2⁵³ into `0x…` strings for the UI.
* **Concolic without execution:** inputs are interpreted on the IR. Seed values and the recorded trace come from an isolated M3 run (breakpoint registers + first-hit coverage of the function's blocks).

## Commands and results

| Command | Result |
|---|---|
| `cargo test --workspace` | **206 passed**, 0 failed |
| `cargo test -p ve-symex --test research` | 13 passed (z3 4.8.12) |
| `cargo test -p ve-services --test m4_research` | 2 passed (incl. Docker-isolated run for trace import) |
| `cargo clippy --workspace --all-targets -- -D warnings` | clean |
| `cargo clippy` desktop crate | clean |
| `RUSTC_BOOTSTRAP=1 cargo clippy -Zbuild-std --target x86_64-pc-windows-gnu -p ve-runtime-agent -p ve-runtime -p ve-symex -p ve-dataflow -- -D warnings` | clean |
| `cargo fmt --all -- --check` | clean |
| `pnpm -r test` | 21 passed |
| `pnpm -r typecheck` | clean |
| `pnpm e2e` (Playwright, real core) | **7 passed** (M1 ×2, M2 ×3, M3, M4) |

## Acceptance

| Requirement | Evidence |
|---|---|
| Fixtures for branches, loops, aliases, calls, unsupported instructions | `research.rs`: `branch_finds_the_magic_value_elf_and_pe`, `nested_has_four_paths_and_one_infeasible_branch`, `loop_needs_its_bound`, `aliasing_stores_are_modelled`, `calls_inline_or_summarized`, `unsupported_instruction_ends_the_path_with_a_reason` |
| Strategy comparison under equal budgets (states, solver calls, coverage, wall time) | `strategies_compare_under_equal_budgets_and_are_reproducible`; `research.compare`; UI Strategy Comparison (`m4-06-strategies.png`). Measurements in [TESTING.md](../TESTING.md#m4-research-tests) |
| Reproducibility for a fixed configuration | same test: identical digests for two runs per strategy |
| Explicit timeout/unknown handling | `timeout_and_unknown_are_explicit` (no solver → `unknown`, 1 ms timeout → `timeout`, `keep_on_unknown`); metrics count them separately (Solver Metrics panel) |
| Pause/resume from a checkpoint | `pause_resume_from_checkpoint_matches_an_uninterrupted_run` (JSON round trip, same findings and digest); services test pause → checkpoint → restore → finish; UI buttons |
| Pruning explained in the UI | E2E: loop bound 4 on `loop_sum` → Path Tree node `pruned · loop bound` → State & Constraints: "block … was visited more often than the loop bound on this path — this limits completeness" (`m4-04-state-constraints.png`) |
| Taint: labelled evidence vs. hypothesis | `taint_flows_to_memcpy_unless_sanitized`; services `research.taint` with `run_id` adds `evidence` only for sink calls observed in an isolated run |
| Concolic with concrete trace import | `concolic_correlates_an_isolated_run`: research fixture run in Docker with coverage and a breakpoint on `check_magic`; `rdi = 3` imported from the breakpoint registers, correlation `evidence` |

## UI steps and screenshots (`docs/screenshots/m4-*.png`)

1. Import `tests/fixtures/research/research-elf`. The analysis completes. **Solver Metrics** shows the z3 version.
2. Go to `nested`, then **SSA & Dataflow**: SSA with phi nodes; the blocks tab shows idom, frontier, live-in/out and reaching definitions; precision badges. → `m4-01-ssa.png`
3. Go to `check_magic`, then **Symbolic Explorer**. Set the target `reached` and click **Explore**. The finding shows `rdi = 0x1337c0de`; the pruning section shows `complete`. → `m4-02-explorer.png`
4. Explore `loop_sum` with loop bound 4. The pruning section shows `loop bound` and `incomplete`. **Path Tree** draws the states (taken/not taken, pruned dashed). → `m4-03-path-tree.png`
5. Double-click the pruned node. **State & Constraints** shows the explanation, the path predicate with branch provenance, registers, memory writes and path blocks (→ CFG). → `m4-04-state-constraints.png`
6. **Solver Metrics**: queries, cache hits, backend calls, sat/unsat/unknown/timeout, time. → `m4-05-solver.png`
7. **Strategy Comparison** for `nested`: four columns with equal budgets. → `m4-06-strategies.png`
8. **Taint Flow**: `copy_unsafe` shows `arg:rdx → memcpy(arg 2)` (exact, hypothesis); `copy_safe` shows 0 flows and the sanitizer `sanitize_len`. → `m4-07-taint.png`
9. **Concolic**: `check_magic` from seed `rdi=0` generates `rdi=0x1337c0de`, which reaches the target. → `m4-08-concolic.png`

## Limitations

* **Lifter coverage bounds the engine:** unsupported instructions (most SSE/AVX, some `mul/div`, string instructions) end a path as `unsupported`; intrinsics produce unconstrained outputs.
* **Indirect targets:** symbolic jump/call/return targets are not enumerated (`symbolic_target`), so jump tables remain completeness boundaries.
* **Memory assumptions:** unconstrained initial memory outside the image; globals start with their image values; symbolic pointers are assumed not to point into the explored stack.
* **Call models:** `havoc`, `return_const` and `terminate` only; no libc semantics (e.g. `memcpy`, `strlen`).
* **Strategies on small fixtures:** run to exhaustion, they explore the same state set and differ only in order (steps to first finding). Larger targets are needed for meaningful coverage differences under budgets.
* **Solver processes:** one process per query (~2–5 ms start-up). There is no in-process backend yet.
* **Trace correlation:** uses M3's first-hit coverage, so it is per function and meaningful only when the function runs once in the recorded run.
* **Windows:** the new breakpoint registers in the Windows agent are compiled and clippy-clean, but not executed (no Windows host; the same open item as M3). PE symbolic exploration is tested statically with the MinGW fixture.
* **Taint:** intraprocedural with callee names; interprocedural taint through summaries is not implemented.

## Migration notes

* **Project schema 4 → 5:** new table `research_records`. Older files migrate on open and save as schema 5.
* **Settings:** new `research` section (`solver_program = "z3"`, `solver_args = ["-in", "-smt2"]`). Existing settings files load unchanged.
* **Layout:** version 5 (research panels). Saved layouts fall back to the default once.
* **Agent protocol:** `breakpoint` events gain an optional `registers` map (`skip_serializing_if` empty, `default` on read), compatible both ways.
* **Commands:** the IPC contract grows from 80 to 97 commands.
* **Icon:** `app-icon.svg` is superseded by `app-icon.png`. The SVG may still exist in the Windows folder (deletion is not permitted there) and is unused.

## Next-milestone contract (proposal, to align with `VAST_ETHER_MILESTONE_05.md` — Vulnerability Research & Security Analysis)

1. **Finding model:** versioned `Finding`/`Evidence`/`Hypothesis`/`Reproduction`/`MitigationObservation`/`ConfidenceAssessment`, stored in a new project table. M4's labels map directly: `hypothesis` (taint, symbolic models) → evidence of kind `static`/`symbolic`; isolated-run observations → `dynamic`; precision → confidence inputs.
2. **Memory-safety detectors** built on M4: out-of-bounds checks as symbolic queries on store/load addresses against stack frame and allocation bounds; UAF/double-free from allocation-event traces (M3 API-call collectors on `malloc`/`free`/`HeapAlloc`) correlated with alias information; integer overflow as `sat` queries on arithmetic feeding sizes. Synthetic vulnerable/fixed fixture pairs with false-positive/false-negative counts.
3. **Libc models** for the symbolic engine (`memcpy`, `strlen`, `malloc` with symbolic bounds) and interprocedural taint through summaries. These are prerequisites for meaningful detector precision.
4. **Mitigation matrix** from the existing M2 PE metadata (declared/observed/effective) plus M3 runtime mitigation events, explicitly separated from exploitability.
5. **Validation loop** reusing M3 isolation: hypothesis → isolated test case (consent, policy, budgets) → observation → classification `confirmed`/`not_reproduced`/`inconclusive`/`invalid`; crash-input minimization for owned fixtures; patched-build re-runs via the M2 patch/export pipeline.
6. Carried over: run the Windows agent on a real Windows guest (now including breakpoint registers), lifter coverage of SSE/AVX data movement.
