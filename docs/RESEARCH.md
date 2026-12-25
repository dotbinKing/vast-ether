# Research engines (M4)

VAST ETHER M4 adds an analysis substrate on top of `ve.ir/1` and three research engines: bounded symbolic execution, concolic execution and taint/dataflow. Everything here is **static or symbolic**: the binary is interpreted from its lifted IR and never executed on the host. Concrete behaviour comes only from sealed M3 runs inside an isolation boundary.

```
ve-ir (ve.ir/1)
  └─ ve-dataflow   CFG over IR, dominators/frontiers, SSA, liveness, reaching definitions,
  │                stack/global abstract interpretation + alias interface, function summaries,
  │                taint with sources/sinks/sanitizers; precision label on every fact
  └─ ve-symex      expressions + simplifier, SMT-LIB2 backends (process per query), solver
                   front-end (trivial decisions, slicing, canonical cache, metrics),
                   symbolic state (registers, byte memory, path predicate with provenance),
                   explorer (strategies, budgets, pruning, subsumption, merging, assumptions,
                   checkpoints, reproducible digests), concolic search, BinaryProgram adapter
ve-services  research.* commands, worker threads, records in the project (schema 5)
desktop      Symbolic Explorer, Path Tree, State & Constraints, Solver Metrics,
             Strategy Comparison, Taint Flow, SSA & Dataflow, Concolic
```

## 4.1 Analysis substrate

| Fact | Where | Precision |
|---|---|---|
| CFG over IR blocks, unresolved transfers, direct calls | `ve_dataflow::IrCfg` | `exact` without unresolved transfers, else `under` |
| Dominators, immediate dominators, dominance frontiers | `Dominators::compute` (Cooper–Harvey–Kennedy) | exact on the CFG |
| SSA (phi placement on frontiers, dominator-tree renaming, versioned names `rax.3`) | `ssa::SsaFunction` | `over` when call effects come from the ABI default instead of a summary |
| Liveness (backward may), reaching definitions (forward may) | `flow` | exit blocks have empty live-out (callers not modelled) |
| Stack/global memory objects, `rsp` tracking, alias queries | `absint::analyze`, `AliasAnalysis` trait, `StackGlobalAlias` (`stack-global/1`) | `MustAlias` / `NoAlias` / `MayAlias`; unknown bases are `MayAlias` |
| Interprocedural summaries (inputs, clobbers, stack delta, memory effects, callees) | `summary::summarize`, `summarize_all` (fixpoint rounds) | every field is `Labeled<T>{value, precision, assumptions}` |
| External-call models | engine `CallModel` (`havoc`, `return_const`, `terminate`) | approximation recorded on the path |

IR semantics are those of `ve.ir/1` (the IR documentation); the symbolic engine is versioned separately as `ve.symex/1` (checkpoints and records carry it).

## 4.2 Symbolic and concolic execution

* **State**: all GPRs and flags start as `in.<reg>` symbols except a concrete `rsp` (`0x7ff000000000`) whose top holds a return sentinel. Memory is a list of byte writes; reads build `ite` chains over symbolic addresses, fall back to image bytes (`.bss` reads as zero) and otherwise to the initial array `mem0`. Values above a size budget are replaced by fresh variables (recorded).
* **Region separation**: symbolic pointers are assumed not to point into the explored stack frames — recorded on every state as an approximation. Addresses with the same symbolic base and different constant offsets never alias.
* **Solver**: SMT-LIB2 `QF_ABV` scripts go to an external solver (default `z3 -in -smt2`, configurable in `research.solver`; empty = no solver). One process per query, killed after `timeout + 2 s`. Results are `sat` (with model), `unsat`, `unknown{reason}`, `timeout` or `error`, counted separately. The front-end decides constant queries without the solver, slices the path predicate to constraints sharing variables with the query, and caches `sat`/`unsat` by the canonical (sorted) script text — never `unknown`/`timeout`.
* **Concolic**: `concrete_inputs` makes the explorer follow one path; branches whose condition evaluates under the inputs are decided concretely, others (depending on havocked call results or unconstrained memory) by asking which side is consistent with the inputs (`decided_by: solver`, or `ambiguous`). Generational search negates each branch after the prefix it was derived from. Seed values can be imported from the registers of an M3 breakpoint event (`ve-agent` now reports GPRs at user breakpoints on Linux and Windows).

## 4.3 Path explosion

| Mechanism | Behaviour |
|---|---|
| Strategies | `dfs`, `bfs`, `coverage` (uncovered block first, then least-visited block, then state id), `random` (xorshift seeded by `seed`) |
| Budgets | `max_states`, `max_steps`, `max_instructions`, `max_solver_calls`, `max_wall_ms` (not reproducible), `solver_timeout_ms`, `max_depth`, `loop_bound`, `max_call_depth`, `max_expr_size` |
| Checkpoints | the full explorer state (queue, records, final states, coverage, visits, stats, findings, rng, subsumption table, solver cache and metrics) as JSON; `Explorer::resume` continues it — a resumed run produces the same digest as an uninterrupted one |
| Constraint caching | canonical script text → result |
| Subsumption | a state at a block start is pruned if an earlier state there had the same store signature (registers, memory, call stack) and a subset of its constraints |
| Loop bounds | visits per block per path |
| Function summaries | `inline_calls = false` or a `call_models` entry summarizes a call (caller-saved registers and flags fresh, `rsp += 8`); a summarized call to a target counts as reaching it |
| State merging | `merge = true`: states at the same pc with the same call stack and the same write addresses merge; differing registers and memory values become `ite(suffix_a, a, b)` and the path becomes `prefix ∧ (suffix_a ∨ suffix_b)`. In merge mode the queue is ordered by (deepest frame, lowest address) so states meet at join points |
| Assumptions | `{id, text, provenance}` preconditions over entry registers (`rdi < 0x100`, `rsi != rdi`, signed `<s`…); each is parsed and checked for satisfiability with the earlier ones before the run (contradictions are rejected). A branch that is unsat *with* but sat *without* the assumptions is pruned with reason `assumption{ids}` and counted per assumption |
| Counterexamples | concolic runs check every assumption against the concrete inputs they used; a violating input is reported as a counterexample (the assumption excludes real behaviour) |

**Prune reasons**: `infeasible`, `assumption`, `solver_unknown`, `solver_timeout`, `solver_error`, `loop_bound`, `depth_bound`, `call_depth`, `subsumed`, `merged`, `avoided`, `budget`, `symbolic_target`, `no_code`. Each has an explanation text. Every reason except `infeasible`, `subsumed`, `merged` and `avoided` may hide feasible behaviour and becomes a **completeness boundary** in the report; unsupported instructions end the path and are boundaries too. `complete = true` only if there are none.

**Reproducibility**: the report digest is SHA-256 over the report without wall-clock fields, the wall budget and the solver version. A fixed configuration (including `seed`) gives the same digest; equal-budget comparisons therefore use step budgets.

## 4.4 Taint and dataflow

Sources: entry registers or the return value of a named callee. Sinks: a call argument of a named callee, a store address, an indirect jump/call target, the return value. Sanitizers: callees whose return value is clean. Propagation through registers, stack/global memory (via the alias interface) and, optionally, unknown calls. Every flow carries the source labels, the instruction path, a precision (`exact` = must-flow, `over` = a may-alias or unknown-call step was used) and the label `hypothesis`. With `run_id`, the service looks for the sink call among the run's recorded API calls and adds a dynamic entry labelled `evidence` (the call was observed in isolation; the taint path itself stays a hypothesis) or `hypothesis` (not observed).

## 4.5 Research UI

| Panel | Content | Links |
|---|---|---|
| Symbolic Explorer | configuration (function, targets, avoid, strategy, budgets, loop bound, solver timeout, seed, assumptions, engine options), start / pause / resume / cancel / checkpoint / restore, live statistics, findings with models, pruning counts, completeness boundaries, assumption statistics, approximations, digest | findings → state; coverage → CFG overlay |
| Path Tree | state tree (taken / not-taken edges, kinds coloured: target, returned, pruned with completeness impact, sound pruning, unsupported); filter "targets & boundaries" | double-click → State & Constraints |
| State & Constraints | status and **pruning explanation** (with completeness impact), model, path predicate with provenance (branch address + direction, assumption id, merge), copy as SMT-LIB2, registers, memory writes, path blocks, approximations | addresses → disassembly; path → CFG |
| Solver Metrics | backend status/version, solver executable, queries/trivial/cache hits/backend calls, sat/unsat/unknown/timeout/error, sliced constraints, time | — |
| Strategy Comparison | all four strategies with equal budgets and seed: outcome, steps, instructions, states, forks, completed paths, solver calls, cache hits, unknown/timeout, coverage, findings, completeness, wall time, digest | — |
| Taint Flow | sources/sinks/sanitizers, optional run correlation, flows with precision and evidence label, sanitized sites, assumptions | path → disassembly / CFG |
| SSA & Dataflow | SSA text, blocks with idom, frontier, live-in/out, reaching definitions, summary with precision | block → disassembly |
| Concolic | seed inputs, optional run + breakpoint, runs (inputs, origin, status, new blocks, targets), correlation with the recorded trace, assumption counterexamples | run → CFG overlay; divergence → disassembly |

## Limits (honest list)

* The lifter's unsupported instructions (most SSE/AVX, `mul/div` variants, string instructions) end symbolic paths (`unsupported`); intrinsics make their outputs unconstrained.
* Symbolic jump/call/return targets are not enumerated (`symbolic_target`), so jump tables are a completeness boundary.
* Initial memory outside the image is unconstrained; globals start with their image values; symbolic pointers are assumed disjoint from the explored stack.
* Calls are either stepped into (internal functions) or summarized by havoc; no libc models beyond `return_const`/`terminate`.
* Two conditional branches in one IR instruction are not modelled (terminates the path; does not occur in the x86-64 lifter).
* Coverage events of M3 are first hits per run; trace correlation uses only the explored function's own blocks.
* The solver is an external process; no solver means every non-trivial query is `unknown` and is reported as such.
