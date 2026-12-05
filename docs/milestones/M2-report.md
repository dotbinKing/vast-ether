# Milestone 2 — delivery report

Version 0.2.0-alpha.1 · 2026-11-22 · Scope: the M2 specification (gap analysis: [M2-gap-assessment.md](M2-gap-assessment.md)) plus binary patching (requested during M2). Packaging, installers, signing, licensing and the icon are out of scope until all milestones are done.

## 1. Implementation summary

| Area | What | Main paths |
|---|---|---|
| Events | `EventEnvelope` with project/analysis/run/span/parent span/plugin IDs, timestamp, schema version; JSONL event log | `crates/ve-module-api/src/events.rs`, `crates/ve-module-host/src/bus.rs`, `crates/ve-services/src/lib.rs` |
| Jobs | deadlines + watchdog (`timed_out`), job journal and recovery | `crates/ve-module-host/src/jobs.rs`, `crates/ve-services/src/journal.rs` |
| Persistence | schema 2 (`assets`) and 3 (`patches`) with migrations; version-aware content digest; real schema-1 fixture | `crates/ve-project/src/{schema,store,model}.rs`, `tests/fixtures/projects/m1-schema1.vether` |
| 2.1 Ingestion | folders, drag & drop, exclusions, limits, SHA-256 de-duplication, content sniffing, progress, cancel, provenance | `crates/ve-services/src/ingest.rs`, `apps/desktop/src/core/drop.ts` |
| 2.2 PE metadata | bounded parser for all PE structures, mitigations declared/observed/effective, toolchain hints, anomalies; TLS callbacks as seeds; `vether pe` | `crates/ve-loader-pe/src/meta.rs`, `crates/ve-loader-pe/tests/crosscheck.rs`, `crates/ve-cli/src/main.rs` |
| Fixtures | DLL, TLS + resources EXE, no-mitigation EXE, 13 corrupt samples | `tests/fixtures/src/sample_{dll,tls}.c`, `sample_tls.rc`, `tooling/build-fixtures.sh`, `tooling/make-corrupt-fixtures.py` |
| 2.3 Typed analysis | typed operands and effects, strings + string xrefs, constants index, edge provenance/confidence, CFG budget | `crates/ve-disassembly/src/operand.rs`, `crates/ve-decoder-x86/src/lib.rs`, `crates/ve-analysis/src/{strings,constants,views}.rs`, `crates/ve-services/src/inspect.rs` |
| 2.4 IR | `ve.ir/1` types, validation, text form, evaluator; x86-64 lifter; function IR and coverage | `crates/ve-ir/`, `crates/ve-decoder-x86/src/lift.rs`, `crates/ve-analysis/src/ir.rs` |
| Patching | requests → ops, replay, export, PE fields, add section; assembler | `crates/ve-patch/`, `crates/ve-decoder-x86/src/asm.rs`, `crates/ve-services/src/patching.rs` |
| 2.5 UI | PE Headers, Sections, Imports / Exports, Strings, IR, Instruction, Constants, Patches; patch dialog; status bar address forms; go-to prefixes; popouts; interrupted jobs; graph budget | `apps/desktop/src/views/{PeViews,InspectViews,PatchesPanel}.tsx`, `apps/desktop/src/shell/PatchDialog.tsx`, `apps/desktop/src/core/address.ts`, `packages/workspace/src/layout.ts`, `packages/graph-ui/src/layout.ts` |
| Contract | 57 commands (Rust enum + TS mirror), M2 DTO types | `crates/ve-module-api/src/events.rs`, `packages/module-sdk/src/contract.ts` |
| Docs | all documentation in English; new API, IR, patching docs, ADR-0007…0009 | `README.md`, `docs/` |

## 2. Decisions and trade-offs

- **Own PE metadata parser + goblin cross-check** (ADR-0007): two independent parsers must agree; costs ~2,200 lines of parser code, gains partial results on malformed input and full control of limits.
- **Mitigations as declared / observed / effective** with evidence and confidence; Authenticode is "present", never "verified". GCC/Clang stack protectors are not visible in headers and are reported as `unknown` (confidence 0.3) rather than guessed.
- **Derived indexes on demand** (strings, constants, operand detail, IR) instead of persisting them: keeps projects and memory small; first query on a 143 MB library costs < 1 s.
- **Own typed IR** (ADR-0008) with explicit `unknown`/`unsupported`; SSA deferred to the next milestone, the instruction-level IR does not need to change for it.
- **Patching on an immutable original** (ADR-0009): reversible, reproducible, provenance kept; inserting bytes mid-file is not offered.
- **Assembler by encode round trip** instead of opcode tables or Keystone: no native dependency, never emits an encoding that decodes differently.
- **Graph budget** of 1000 CFG blocks / 400 call-graph nodes based on measured ELK timings; truncation is flagged, layout runs in a worker.
- **Module API stays 0.1.0** because all extensions are additive with defaults.

## 3. Commands and exact results

```bash
cargo test --workspace --exclude vast-ether-desktop           # 142 passed, 0 failed
cargo clippy --workspace --exclude vast-ether-desktop --all-targets -- -D warnings   # clean
cargo clippy -p vast-ether-desktop --all-targets -- -D warnings                    # clean
cargo fmt --all -- --check                                    # clean
pnpm -r typecheck                                             # clean (6 projects)
pnpm -r test                                                  # 21 passed (4+3+3+3+3+5)
pnpm --filter @vast-ether/desktop build && VE_CHROME=/usr/bin/google-chrome pnpm e2e   # 5 passed, 4 consecutive green runs
cd fuzz && RUSTC_BOOTSTRAP=1 cargo fuzz run <target> -- -max_total_time=<s>
cargo run --release -p ve-services --example m2_bench -- <file>
```

| Measurement | Result |
|---|---|
| PE cross-check vs. goblin | equal on 5 fixtures (headers, sections, directories, exports, imports, TLS callbacks, CodeView, unwind) |
| Assembler round trip | 9,725 / 9,725 fixture instructions |
| IR differential | 20,200 randomised cases equal to the reference model |
| Lifter coverage | fixtures 97.7–100 %; libwebkit2gtk 97.6 %, libLLVM 97.0 % (first 2 M instructions) |
| Fuzzing (ASan) | `pe_meta` 51,711 · `lift_x86` 1,355,464 · `asm_x86` 6,390,013 · `loaders` 119,472 · `analysis` 14,510 executions in the final runs; 3 findings fixed with regression tests |
| Performance | libwebkit2gtk 94.9 MB: analysis 6.9 s, 142,312 strings in 0.26 s, constants index 0.45 s, peak 834 MB · libLLVM.so.20.1 143.5 MB: analysis 8.8 s, 468,114 strings in 0.59 s, constants 0.66 s, peak 1,185 MB |
| M1 optimisation | 199.5 MB library: analysis 23.9 → 15.0 s, peak 4.27 → 3.18 GB, reopen 3.68 → 2.31 GB |

Details: [TESTING.md](../TESTING.md).

## 4. UI walkthrough (acceptance)

Automated in `apps/desktop/e2e/m2-pe.spec.ts`; screenshots in `docs/screenshots/m2-*.png`.

1. **Import a PE**: Ctrl+O (or drag files/folders onto the window) → `sample-pe-x64-tls.exe`; analysis runs in the background.
2. **Inspect mitigations**: *PE Headers* → *Mitigations*: ASLR yes/yes/yes, CFG no, SafeSEH n/a; click a row for evidence (`m2-01-mitigations.png`). *TLS & Debug* lists the TLS callbacks; *Resources* shows version info 1.2.3.4 (`m2-02-resources.png`).
3. **Inspect imports**: *Imports / Exports* → filter `MessageBoxW` → click → *XRefs* lists the call sites (`m2-03-import-xrefs.png`).
4. **Inspect an xref**: click a reference → the cursor moves; status bar shows VA, RVA, offset and section; *Instruction* shows typed operands, register/flag effects and IR (`m2-04-instruction.png`).
5. **Navigate to a function and open its CFG**: *Functions* → `main` → *Control Flow* (layout time in the toolbar, `m2-05-cfg.png`); *IR* shows `ve.ir/1` for the function (`m2-06-ir.png`).
6. **Strings**: search "wide string fixture" → UTF-16LE string with xrefs (`m2-07-strings.png`).
7. **Reopen the saved project**: Ctrl+Shift+S → New Project → Ctrl+Shift+O → functions and PE data intact (`m2-08-reopened.png`).
8. **Patch and export** (`m2-patch.spec.ts`): right-click an instruction → *Patch Instruction…* → preview → Apply; palette *Edit PE Header Field…* → clear `DYNAMIC_BASE`; *Patches* → *Export…*; *Re-analyse*; revert (`m2-10-patch-dialog.png`, `m2-11-patches-panel.png`, `m2-12-after-revert.png`).
9. **Folder ingestion** (`m2-pe.spec.ts`): dropping a folder imports 1, detects 1 duplicate, rejects 1 corrupt file and skips 1 non-binary (`m2-09-drop-ingest.png`).

## 5. Limitations

- **Windows not built or tested here**; PE fixtures are MinGW-built. MSVC-specific metadata (Rich header, POGO, REPRO, GuardCF tables) is covered by synthesised unit tests and fuzzing, not by MSVC-built fixtures.
- **Tauri webview not rendered** in the headless environment; the UI is verified in Chrome. Native drag & drop is tested through the same code path via an event, not through the OS.
- **Large inputs**: ≥ 500 MB not measured (extrapolated ≈ 8 GB peak).
- **UI latency** p95 not measured (no reference hardware).
- **Lifter**: SIMD, x87, string instructions, `mul`/`div`, rotates, bit tests and far transfers are `unsupported`; overflow flags of 64-bit `imul` are `unknown`.
- **Jump tables** remain `unresolved`.
- **Patching**: after a patch, listings use the previous analysis until re-analysed (flagged as stale); no mid-file insertion; the assembler supports x86-64 only.
- **Authenticode** signatures are not verified.

## 6. Migration notes

- Project schema 1 and 2 files open and migrate automatically (in memory; the file changes only when saved). Schema-3 files cannot be opened by v0.1.0-alpha.1 (`version_mismatch`).
- Saved UI layouts from earlier versions are replaced by the new default (layout version 3) because panels were added.
- `events.poll` now returns `EventEnvelope`s (`{schema_version, seq, timestamp, …, event}`) instead of `{seq, event}`; consumers that only read `event` keep working.
- `analysis.cfg` returns at most 1000 blocks by default (`max_blocks`); graph edges have `provenance` and `confidence`.
- `JobStatus` gains `timed_out`; settings gain `analysis_timeout_s` (default 1800).
- `BinaryInfo` gains `tls_callbacks` (default empty for older stored structures).
- The project stores the original input even after patching; patched bytes are derived.

## 7. Next milestone contract (proposed M3)

Deliver, with tests, docs and UI E2E per module:

1. **SSA and data flow** on `ve.ir/1` (phi nodes, dominator-based renaming, def-use, constant propagation, stack variables) — acceptance: SSA of every fixture function validates; constants propagate through at least `mov`/`add`/`lea` chains.
2. **Jump-table recovery** from SSA with provenance `jump_table` — acceptance: the `switch` in `sample_tls.c` and `classify` in `sample.c` produce resolved edges.
3. **Lifter coverage ≥ 99.5 %** on the fixtures and ≥ 99 % on libLLVM (SSE/AVX moves and logic, `mul/div`, rotates, bit tests, string instructions).
4. **Scale**: 500 MB input under 4 GB peak (struct-of-arrays instruction tables, lazy chunk decoding), measured in CI.
5. **Windows**: build and E2E on Windows with MSVC-built fixtures; Rich/POGO/REPRO/GuardCF validated against real binaries.
6. **Patching follow-ups**: incremental re-analysis of patched functions, diff/IPS export.
