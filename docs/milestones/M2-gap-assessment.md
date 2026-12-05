# M2 — Gap Assessment (repository state v0.1.0-alpha.1 + VE-002 optimisations)

Legend: ✅ exists and tested · ◐ partial · ✗ missing. "Plan" names the crate/file that closes the gap.

## Cross-cutting contract

| Requirement | State | Existing code | Gap / plan |
|---|---|---|---|
| Domain crates, versioned interfaces, thin Tauri boundary | ✅ | `crates/*`, `ve-module-api` (API 0.1.0), `src-tauri/src/lib.rs` (single `ve_invoke`) | keep; bump module API to 0.2.0 for new data types |
| Correlated structured events (`project_id`, `analysis_id`, `run_id`, `span_id`, `parent_span_id`, `plugin_id`, `timestamp`, `schema_version`) | ✗ | `ve-module-api::Event` (untagged payload only), `ve-module-host::bus` | `EventEnvelope` in `ve-module-api::events`, spans in `ve-services`; envelopes in `events.poll` |
| Durable state via repositories, transactional, migrations, provenance, typed errors | ◐ | `ve-project` (SQLite, schema 1, migration scaffold), `VeError` | schema 2 with real v1→v2 migration test (`tests/fixtures/projects/m1-schema1.vether`), assets/provenance tables |
| Cancellable jobs with timeouts, budgets, progress, recovery | ◐ | `ve-module-host::jobs` (cancel, progress, panic isolation), `ResourceLimits` | per-job deadline watchdog, budget reporting, job journal + `jobs.interrupted` / resume |
| Untrusted input handling | ✅ | bounds-checked loaders, limits, fuzzing | extend to new PE directories, ingestion size limits |
| Dockable panels, detachable windows, multi-monitor, keyboard, focus states | ◐ | FlexLayout docking, keyboard map, focus rings | detachable panel windows with cross-window cursor sync |
| Unit tests, fixtures, error paths, docs, UI E2E per module | ◐ | 85 Rust, 17 Vitest, 2 Playwright | new tests for every M2 module + M2 acceptance E2E |
| English product language | ◐ | code/UI/logs English; docs German | translate docs |

## 2.1 Ingestion, integrity, assets

| Requirement | State | Existing | Plan |
|---|---|---|---|
| File chooser | ✅ | `binary.import`, native dialog | — |
| Drag-and-drop files/directories | ✗ | — | Tauri `onDragDropEvent` → `ingest.start`; browser fallback (path prompt) |
| Recursive directory scan, exclusions | ✗ | — | `ve-services::ingest` job: walk, glob-style exclusions, depth/count limits |
| Duplicate detection by SHA-256 | ◐ | `BinaryId` = SHA-256, session dedup | report duplicates explicitly in ingest results |
| Size limits, progress, cancellation | ◐ | `check_file_size` | ingest as job with progress + cancel |
| Immutable bytes / CAS, filenames, provenance, timestamps, warnings | ◐ | `inputs` + `blobs` tables, diagnostics | `assets` provenance record (source path, discovered-via, import time, importer version, warnings) |
| Content-based format detection, graceful rejection | ✅ | `detect_format`, loader errors | record rejected files with reason |

## 2.2 PE loader & security metadata

| Requirement | State | Existing | Plan |
|---|---|---|---|
| DOS/NT/optional headers | ◐ | parsed internally by `object`, only image base/entry exposed | `ve-loader-pe::meta` → full header model |
| Sections, imports/exports | ✅ | `ve-loader-pe` | add per-section characteristics + entropy |
| Relocations | ✗ | — | base relocation blocks + counts by type |
| Resources | ✗ | — | resource tree summary (types, names, languages, sizes), bounded recursion |
| TLS | ✗ | — | TLS directory + callbacks (also function seeds) |
| Debug directories | ✗ | — | CodeView (PDB path/GUID/age), POGO, REPRO, ex-DLL characteristics (CET) |
| Exception/unwind | ◐ | RUNTIME_FUNCTION begin addresses as hints | unwind info (version, flags, prolog, frame register, handler) |
| Distinct RVA/VA/offset types, conversion tests incl. unmapped/malformed | ✅ | `ve-foundation::address`, `MemoryMap` tests | add PE-specific conversion tests on new fixtures |
| ASLR/NX/CFG/SafeSEH/signature/load config | ✗ | — | `mitigations` report: declared flags with evidence; runtime behaviour explicitly "not observed (static analysis)" |
| Compiler/linker hints with evidence & confidence | ✗ | — | Rich header, linker version, section/import fingerprints → `hints[]` with evidence + confidence |
| Cross-check against independent parser | ✗ | — | `goblin` as dev-dependency, field-by-field comparison test |
| ≥3 good PE fixtures incl. DLL, corrupt samples, non-PE | ◐ | 2 EXE fixtures, synthetic corruptions | add DLL, TLS+relocation EXE, mitigations-off EXE, resource EXE, truncated/corrupt files |

## 2.3 Disassembly & discovery

| Requirement | State | Existing | Plan |
|---|---|---|---|
| Pluggable decoder | ✅ | `Decoder` trait, iced adapter | — |
| Typed operands, architecture semantics | ✗ | text operands only | `Operand` model (reg/imm/mem/branch) in `ve-disassembly`, filled by iced adapter |
| Discovery from entry, exports, unwind, direct calls | ✅ | `ve-analysis::pipeline` | + TLS callbacks |
| Explicit unresolved indirect branches | ✅ | `Unresolved` | — |
| CFG/call graph with provenance and confidence | ◐ | provenance on functions | per-edge `confidence` (certain / heuristic) and `provenance` |
| XRefs for calls, branches, constants, strings | ◐ | calls, branches, data, imports | string extraction + string xrefs; constant index |

## 2.4 IR

| Requirement | State | Plan |
|---|---|---|
| Architecture-neutral typed IR (regs, flags, mem, side effects, control transfer, explicit unknown) | ✗ | new crate `ve-ir` |
| Lifting interface + x86-64 subset, unsupported marked | ✗ | `ve-ir::lift::Lifter` trait, `ve-ir-x86` lifter |
| Serialization version, SSA roadmap, round-trip/invariant tests | ✗ | `ve.ir/1` JSON schema, `validate()`, concrete evaluator for semantic tests, coverage report |

## 2.5 UI

| Requirement | State | Plan |
|---|---|---|
| Binary Explorer, Disassembly, CFG, Call Graph | ✅ | — |
| PE Header Inspector, Sections, Imports/Exports, Strings tabs | ✗ | new panels |
| Synchronised selection, RVA/VA/offset everywhere, search, jump, history, bookmarks | ◐ | VA everywhere; add RVA/offset in status bar, properties, tables |
| Scalable graph layout, zoom/pan, minimap, node details, edge types, performance budget | ◐ | add budget (block/line caps + measured layout time) and node detail panel |

## Order of work

1. Cross-cutting: event envelopes, job deadlines/journal, schema 2 migration.
2. PE metadata + fixtures + goblin cross-check; ingestion jobs.
3. Typed operands, strings, constants, edge confidence.
4. `ve-ir` + x86-64 lifter + evaluator + coverage.
5. UI panels, drag & drop, detachable windows, M2 acceptance E2E.
6. Docs in English, report.

## Outcome (v0.2.0-alpha.1)

All ✗ and ◐ items above were implemented in this milestone; see [M2-report.md](M2-report.md) for paths and test evidence. Deviations from the plan:

- **Module API version** stays 0.1.0: the new decoder capabilities (`detail`, `immediates`) and the `Lifter` trait are additive with defaults, so existing modules remain compatible. A breaking change will bump it.
- **Detachable windows** use FlexLayout popouts in the same JavaScript context, so no BroadcastChannel synchronisation is needed. Multi-monitor placement was not tested (headless environment).
- **Drag & drop** works through the Tauri drag-drop event; in the browser development mode it shows guidance (browsers do not reveal file paths). The E2E test drives the same code path with an event.
- **Binary patching and export** were added on request during M2 (not in the original gap list).
