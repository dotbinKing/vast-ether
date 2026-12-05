# Testing strategy and results

This report lists only tests and measurements that were actually run. State: 2026-11-22, Linux x86-64 build environment (2 vCPU, 7 GiB RAM), Rust 1.97 stable, Node 24, Chrome for Playwright.

## Test types

| Type | Where | What |
|---|---|---|
| Unit | every crate / TS package | addresses, IDs, errors, manifests, permissions, event bus, jobs and deadlines, journal, memory map, decoder classification and typed operands, IR validation and evaluator, PE metadata pieces (checksum, entropy, Rich header), strings, constants, NOP sequences, graph algorithms, codec, themes, shortcuts, layout, address forms |
| Contract | `ve-module-api::contract` | built-in modules pass the conformance suite; the TS command list equals `CommandName::ALL` |
| Cross-check | `ve-loader-pe/tests/crosscheck.rs` | headers, sections, data directories, exports, imports, TLS callbacks, CodeView, unwind entries of `ve-loader-pe::meta` against **goblin** on 5 PE fixtures; malformed samples never panic |
| Differential | `ve-decoder-x86/tests/lift.rs`; `ve-analysis` | IR evaluator vs. an independent 128-bit reference model for arithmetic, logic and shift flags; instruction boundaries vs. GNU objdump |
| Round trip | `ve-decoder-x86/tests/asm_roundtrip.rs` | every fixture instruction is disassembled, re-assembled and decoded again |
| Integration | `ve-analysis`, `ve-project`, `ve-services`, `ve-patch`, `ve-cli` tests | ingestion (folders, exclusions, duplicates, rejects, truncated inputs with warnings), journal recovery, correlated events, deadlines, PE metadata command, strings/constants/instruction/IR commands, TLS seeds, patch lifecycle (preview, apply, dependencies, export, persistence, revert), schema-1 migration, save/load, tampering, selective export |
| Robustness | loader tests, corrupt fixtures | PE: every byte × 3 masks + every truncation; 13 malformed samples in `tests/fixtures/corrupt` (truncated headers, bad `e_lfanew`, huge section count, out-of-range directories, a fuzzer regression) |
| Fuzzing | `fuzz/` (libFuzzer with AddressSanitizer) | `loaders`, `decoder`, `address`, `project_import`, `analysis`, `pe_meta`, `lift_x86`, `asm_x86` |
| E2E | `apps/desktop/e2e` (Playwright) | real web UI against the real core through the development bridge |

Fixtures are reproducible from `tests/fixtures/src` with `tooling/build-fixtures.sh` (gcc, mingw-w64): ELF non-PIE/PIE/stripped; PE EXE, stripped EXE, **DLL with exports**, **EXE with TLS callbacks, resources and version info**, **EXE without ASLR/DEP/relocations**; corrupt samples are derived deterministically by `tooling/make-corrupt-fixtures.py`.

## Results of this iteration

| Suite | Result |
|---|---|
| Rust (`cargo test --workspace --exclude vast-ether-desktop`) | **142 passed, 0 failed** |
| `cargo clippy --workspace --exclude vast-ether-desktop --all-targets -- -D warnings` and `cargo clippy -p vast-ether-desktop --all-targets -- -D warnings` | clean |
| `cargo fmt --check` | clean |
| Vitest (5 packages + desktop) | **21 passed** |
| `tsc` strict (all packages + desktop) | clean |
| Playwright E2E (Chrome) | **5 passed**, stable in 4 consecutive full runs after fixing test isolation: M2 acceptance (PE import → mitigations with evidence → TLS/resources → sections → imports → xrefs → instruction inspector with IR → function → CFG with layout timing → IR → strings → save/reopen), drag & drop folder ingestion, binary patching (assemble, PE flag, export checked on disk, re-analyse, revert), M1 workflow, settings |
| Assembler round trip | **9,725 of 9,725** fixture instructions (100 %) |
| IR differential | 11,200 arithmetic/logic + 6,000 unary + 3,000 shift cases match the reference model |
| Lifter coverage (fixtures, linear decode of code sections) | 97.7 % (EXE), 97.8 % (TLS EXE), 99.5 % (DLL), 98.4–100 % (ELF) |
| PE cross-check vs. goblin | all fields equal on 5 fixtures |

### Fuzzing (AddressSanitizer)

| Target | Runtime | Executions | Findings |
|---|---|---|---|
| `pe_meta` | 180 s + 300 s | 51,711 in the final run | **1 fixed**: integer overflow on RVA arithmetic near `u32::MAX` (CLR header); all RVA additions are now checked; sample kept in `tests/fixtures/corrupt/` |
| `lift_x86` | 300 s + 420 s | 1,355,464 in the final run | **1 fixed**: `call far` through a 32-bit far pointer produced a 32-bit target (invalid IR); far calls are now `unsupported` |
| `asm_x86` | 300 s | 6,390,013 in the final run | **1 fixed**: 16-bit addressing (`[bx+si]`) reached an assertion inside iced's encoder; such operands are rejected before encoding |
| `loaders` | 180 s | 119,472 | none |
| `analysis` | 180 s | 14,510 | none |

## Performance

Release build, `cargo run --release -p ve-services --example m2_bench -- <file>` (import + analysis through the service API, then the M2 inspection paths; peak resident memory from `VmHWM`):

| Input | Size | Analysis | Strings | String search | Constants index | Constant lookup | IR coverage | Peak RSS |
|---|---|---|---|---|---|---|---|---|
| libwebkit2gtk-4.1.so.0.21.10 | 94.9 MB | 6.9 s | 142,312 in 0.26 s | 0.02 s | 268,047 uses in 0.45 s | 0.002 s | 97.6 % of 2 M insns in 1.7 s | 834 MB |
| libLLVM.so.20.1 | 143.5 MB | 8.8 s | 468,114 in 0.59 s | 0.04 s | 467,991 uses in 0.66 s | 0.001 s | 97.0 % of 2 M insns in 1.8 s | 1,185 MB |
| sample-pe-x64-tls.exe | 0.3 MB | < 0.1 s | 2,992 | < 0.01 s | 550 uses | < 0.001 s | 97.6 % of 6,939 | — |

M1 optimisation measured on libLLVM (Rust toolchain, 199.5 MB) with `vether analyze … --project` (analysis + save + verify; peak via `wait4`): analysis 23.9 s → 15.0 s, peak 4.27 GB → 3.18 GB, reopen + verify 3.68 GB → 2.31 GB (5.3 s), project 228 MB.

Graph layout (ELK layered, Node, single thread, synthetic CFGs): 300 blocks ≈ 1.3 s, 1000 ≈ 2.4 s, 1500 ≈ 3.2 s → budget 1000 blocks / 2.5 s; a vitest test enforces the 300-block case.

## M3 runtime tests

| Suite | What it proves | Boundary |
|---|---|---|
| `ve-runtime-protocol` unit | wire formats round-trip, conservative defaults, confined file names | – |
| `ve-runtime-agent` unit | exports incl. weak glibc symbols, argument decoding, breakpoint rebasing, clock | – |
| `ve-runtime` unit | policy validation, trace seal/verify/tamper/budget, audit chain, runner configs (missing VM typed), Docker/WSL/Hyper-V argument hardening, PDB GUID/age matching | – |
| `ve-runtime/tests/runtime.rs` | consent gate (marker not created), local debug refused by default, no sample on any host command line, lifecycle + API calls + coverage + mitigations, replay + compare, export/import with tamper rejection, crash / timeout / cancel, live inspect + stop + destroy, insufficient privilege (unprivileged attach to init), Docker run without network and verified teardown, sample marker never on host, killed agent → `collector_failed`, reachable canary → `policy_violation`, **VM run in QEMU** (observe, stop, destroy), missing VM typed | local (trusted fixtures), Docker, QEMU/TCG |
| `ve-services/tests/m3_runtime.rs` | import + analyse → isolated run with coverage mapped to functions → events paging → symbolize (analysis provenance) → audit chain → replay + compare → save → reopen with identical trace, digest and coverage; typed errors | Docker (falls back to local debug) |
| `apps/desktop/e2e/m3-runtime.spec.ts` | UI acceptance: launcher, consent dialog, live timeline, coverage overlay in the CFG, environment, policy edit, live memory map, stop, destroy, replay, compare, save/reopen traces | Docker |
| Windows cross-check | `cargo build` and `cargo clippy -D warnings` for `x86_64-pc-windows-gnu` (`ve-runtime-agent`, `ve-runtime`) | compile only |

Environment used for this iteration: Linux x86-64 host (no KVM, no Windows), Docker 28 with the local image `vast-ether/runtime-test:1`, QEMU 8 (TCG) booting an Ubuntu kernel with the generated initramfs (~4 s per boot).

Results (M3 iteration): Rust 180 passed / 0 failed (workspace), Playwright 6 passed (M1, M2, M3), clippy `-D warnings` clean (Linux and Windows targets), rustfmt clean.

## M4 research tests

Fixtures: `tests/fixtures/research/src/research.c`, built with `build.sh` (`-O0`, ELF without PIE and a MinGW PE). They are never executed by the research tests.

| Suite | What it proves |
|---|---|
| `ve-dataflow` unit | CFG, dominators/frontiers, SSA phi placement and renaming, liveness, reaching definitions on a diamond |
| `ve-symex` unit | simplifier/folding, SMT-LIB2 output parsing (sat model, unsat, unknown vs. timeout), z3 round trip, symbolic memory with aliasing, assumption parser |
| `ve-symex/tests/research.rs` | **branches** (`check_magic` → `0x1337c0de`, ELF and PE/Win64), **nested** (4 returned paths, 1 infeasible branch explained as unsat, complete), **loops** (`loop_sum` needs the loop bound: finds `n = 10`; with bound 5 → `loop_bound` pruning, incomplete), **aliases** (`*p == 2` iff `p == q`), **calls** (inlined: `x = 5`; summarized: reachable under a recorded approximation), **unsupported instruction** (SSE `movq` ends the path with its mnemonic, incomplete), **timeout/unknown** (no solver → `unknown`, pruned, nothing claimed; 1 ms timeout on the 64-bit mixer → `timeout`; `keep_on_unknown`), **strategy comparison** under equal budgets + **reproducible digests** per strategy, **pause/resume** from a JSON checkpoint equals an uninterrupted run (findings and digest), **merging** keeps coverage, **assumptions** (attributed pruning, contradiction and syntax errors rejected), **concolic** (generated input reaches the target, counterexample to an unsound assumption, trace correlation `evidence`/`hypothesis`), **taint** (`copy_unsafe` → `memcpy(arg 2)` hypothesis; `copy_safe` sanitized) |
| `ve-services/tests/m4_research.rs` | all `research.*` commands end to end: dataflow, taint, assumption validation, exploration on a worker thread with finding and state detail, pause → checkpoint → restore → finish, comparison, concolic, records saved and reloaded with the project; **concolic with a trace from an isolated run** (Docker, coverage + breakpoint registers; `argc = 3` imported as `rdi`, correlation `evidence`) |
| `apps/desktop/e2e/m4-research.spec.ts` | UI acceptance: SSA, explorer finding with model, loop-bound pruning explained in Path Tree and State & Constraints, solver metrics, strategy comparison table, taint flow and sanitizer, concolic input generation (screenshots `m4-0*.png`) |

Strategy comparison on the fixtures (`ve-symex`, z3 4.8.12, equal budgets, seed 7) — steps until the first finding:

| Function | DFS | BFS | Coverage | Random | Total steps (exhaustive) | Solver calls |
|---|---|---|---|---|---|---|
| `loop_sum` (target `reached`) | 52 | 57 | 55 | 55 | 82 | 32 |
| `caller` (target `reached`) | 6 | 5 | 4 | 6 | 6 | 2 |
| `nested` (no reachable target) | – | – | – | – | 16 | 11 |

On these small functions every strategy explores the same state set when run to exhaustion; they differ in order (steps to the first finding) and, under tight budgets, in what is covered. `hard` with a 2 s solver timeout: 2 timeouts, no claim, `complete = false`.

Results (M4): Rust **206 passed / 0 failed** (workspace), Vitest **21 passed**, Playwright **7 passed** (M1, M2, M3, M4), clippy `-D warnings` clean (workspace and desktop crate on Linux; `ve-runtime-agent`, `ve-runtime`, `ve-symex`, `ve-dataflow` for `x86_64-pc-windows-gnu`), rustfmt clean, `tsc` clean.

## Not reached / not measured

| Item | Status |
|---|---|
| ≥ 500 MB inputs | not measured; extrapolated ≈ 8 GB peak. `InsnInfo` is 72 bytes; a compact struct-of-arrays representation is the next memory step |
| UI navigation p95 < 100 ms | not measured (no reference hardware defined) |
| Windows | not built or tested in this environment (Linux only); the PE pipeline is exercised with MinGW-built fixtures, not with MSVC-built binaries |
| Tauri webview | the desktop crate builds and passes clippy; WebKitGTK cannot render in the headless container, so the UI is verified in Chrome; native drag & drop is covered via the same code path with a test event |
| MSVC-specific metadata (Rich header, POGO, REPRO, GuardCF tables) | parser covered by unit tests with synthesised data and by fuzzing; no MSVC-built fixture in the repository |

## Running

Runtime prerequisites (all optional; tests print `SKIP …` when missing):

```bash
cargo build -p ve-runtime-agent
tooling/runtime/make-test-image.sh docker                       # local image, never pulled
tooling/runtime/build-qemu-guest.sh /boot/vmlinuz-$(uname -r) target/debug/ve-agent target/qemu-guest
cargo test -p ve-runtime --test runtime
cargo test -p ve-services --test m3_runtime
```

Research prerequisites: an SMT-LIB2 solver on `PATH` (`apt install z3`; tests print a skip message without it). Rebuild the fixtures with `tests/fixtures/research/build.sh` (gcc + mingw-w64).

```bash
cargo test -p ve-dataflow -p ve-symex
cargo test -p ve-services --test m4_research
```

Windows cross-check from Linux without a prebuilt Windows standard library (needs `rust-src` and mingw-w64):

```bash
RUSTC_BOOTSTRAP=1 cargo clippy -Zbuild-std=std,panic_abort --target x86_64-pc-windows-gnu -p ve-runtime-agent -p ve-runtime -- -D warnings
```

### General


```bash
cargo test --workspace --exclude vast-ether-desktop
cargo clippy --workspace --all-targets -- -D warnings
pnpm test && pnpm typecheck
pnpm --filter @vast-ether/desktop build && VE_CHROME=$(which google-chrome) pnpm e2e
cd fuzz && RUSTC_BOOTSTRAP=1 cargo fuzz run pe_meta -- -max_total_time=300
cargo run --release -p ve-services --example m2_bench -- /path/to/large.dll
```
