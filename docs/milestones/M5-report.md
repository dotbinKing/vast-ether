# M5 delivery report — v0.5.0-alpha.1

Milestone 5 adds evidence-based vulnerability discovery and safe reproduction for binaries the user is authorised to analyse. Static detectors, sanitizer and crash triage, and validation in isolated providers feed one de-duplicated finding model. Every finding states what was observed, how sure VAST ETHER is and which mitigations apply, and never claims exploitability. No exploit construction, bypass chains or ROP/BROP payloads are part of the milestone, and validation never enables networking or runs on the host.

Gap assessment: [M5-gap-assessment.md](M5-gap-assessment.md). Reference: [VULN.md](../VULN.md).

## 1. Implementation summary

| Area | Paths |
|---|---|
| 5.1 Finding model `ve.finding/1`, fingerprints, de-duplication, confidence | `crates/ve-vuln/src/{model,merge}.rs` |
| Analysis form of decompiled functions for detectors | `crates/ve-decompile/src/lib.rs` (`Lowered`, `lower_function`, shared `passes`), `protos.rs` (+12 prototypes) |
| 5.2 / 5.3 Static detectors (10), input provenance, input hints | `crates/ve-vuln/src/detect.rs` |
| 5.2 Sanitizer / crash triage, observations | `crates/ve-vuln/src/triage.rs` |
| 5.4 Mitigation matrix (PE, ELF, runtime), relevance per class, caveats | `crates/ve-vuln/src/mitigations.rs` |
| 5.5 Validation state machine, test-case planning, ddmin, fix verification | `crates/ve-vuln/src/validate.rs` |
| 5.6 Reports (JSON, Markdown, HTML), CWE catalogue | `crates/ve-vuln/src/report.rs` |
| Services: 14 `vuln.*` commands, store, campaign worker, scope checks, correlation | `crates/ve-services/src/vuln.rs`, `runtime.rs` (`prepare_value`, `default_policy`), `commands.rs`, `lib.rs`; `crates/ve-module-api/src/events.rs` |
| Sanitizer builds in isolation | `crates/ve-runtime/src/runner.rs` (`is_sanitizer_build`, plan warning), `lib.rs` exports |
| Project schema 6 (`vuln_records`) | `crates/ve-project/src/{schema,model,store}.rs` |
| UI | `apps/desktop/src/views/FindingsViews.tsx` (Findings Workbench with Overview / Evidence Timeline / Reproduction / Fix Verification / Mitigations, Mitigation Matrix, CWE Explorer, triage), `BehaviorView.tsx` (Triage), `core/{store,commands,events}.ts`, `shell/Chrome.tsx`, `packages/workspace/src/layout.ts` (v8), `packages/module-sdk/src/contract.ts`, `knowledge/concepts.ts` (+9 entries), `styles.css` |
| Fixtures | `tests/fixtures/vuln/{src/*.c,build.sh,SHA256SUMS}`: 13 programs × (vulnerable, fixed), `o2/`, `asan/` (ASan+UBSan, static runtimes), `hardened/v_stack`, `pe/` (4 × 2 mingw builds) |
| Tests | `crates/ve-vuln/src/*` (unit), `crates/ve-vuln/tests/{detectors,robustness,dump}.rs`, `crates/ve-services/tests/m5_vuln.rs`, `apps/desktop/e2e/m5-findings.spec.ts` |
| Docs | `docs/VULN.md`, this report, API, ARCHITECTURE, PROJECT_FORMAT, ROADMAP, README, CHANGELOG, release notes |

## 2. Decisions and trade-offs

* **Detectors on the decompiler's HIR rather than raw IR or the rendered text.** The HIR already has the information the detectors need: calls with convention-derived arguments, stack buffers with sizes, variables and structured conditions. The decompiler gained an analysis API (`lower_function`) that shares the passes with rendering, so detectors and pseudocode see the same program. The trade-off is that detectors inherit the decompiler's precision limits, for example values kept in registers at -O2.
* **Heuristics with stated confidence, not proofs.** Static findings start at low/medium confidence with a written reason and limitation. Confidence rises only with independent evidence: a sanitizer report, a crash in the function, or a matching reproduction.
* **One fingerprint per (binary, defect family, function).** Detectors and adapters that see the same defect from different angles merge, and their evidence is kept side by side. Different builds are deliberately not merged; they are cross-referenced (`ve.correlation`).
* **Validation as a pure state machine** (`ve-vuln::validate`) driven by the services layer. The logic is unit-tested without Docker. The services layer only runs isolated runs and enforces the scope.
* **Consent per campaign, scope per run.** A campaign can need dozens of runs. One explicit consent names the builds (SHA-256), provider, limits and test inputs. Each run then uses its own prepare/start nonce and keeps its normal manifest and audit trail. Every run plan is checked against the scope (provider, `network: none`, sample hash, isolation), and providers without isolation are refused.
* **Non-destructive test inputs only.** Long strings, edge-case numbers, read-only format specifiers, a harmless `echo` marker. Classes that a single run cannot exercise are reported as `inconclusive` with the reason instead of being forced.
* **Mitigations as context.** The matrix records declared and observed state with evidence and a caveat. Findings list only the relevant rows. A fixed statement in matrices, findings and reports separates mitigations from exploitability.
* **Sanitizer builds** need their address-space reservation, so the agent's rlimit is lifted for them in container and VM providers only, where the provider's memory limit stays in force. The plan states it.

## 3. Commands and results

| Command | Result |
|---|---|
| `cargo test --workspace` | 245 passed, 0 failed, 3 ignored (with Docker; includes 15 runtime tests and 4 M5 service tests) |
| `cargo test -p ve-vuln` | 9 unit + 4 detector + 1 robustness tests pass |
| `cargo test -p ve-vuln --test detectors -- --nocapture` | `-O0: TP 13 FN 0 FP 0 other 0`; `-O2: TP 11 FN 2 other 0`; PE 4/4, no hits on fixed PE builds |
| `cargo test -p ve-services --test m5_vuln` | 4 passed: scan → finding → mitigations → reports → save/reopen; refusal of `local-debug`; **Docker validation**: confirmed after 27 runs, input minimised from 40 → 40 bytes (ddmin proved 1-minimality), patched build `fixed`; **ASan run triage**: `heap_overflow` in `dup_name`, correlated with the release build's static finding |
| `VE_SCAN_EXTRA=/usr/bin/ls:/usr/bin/gzip cargo test --release -p ve-vuln --test robustness` | no panics; ls 280 functions / 6 findings in 0.47 s, gzip 140 / 5 in 0.66 s |
| `cargo clippy --workspace --all-targets` | clean |
| `cargo fmt --all` | applied |
| `pnpm exec tsc --noEmit`, `vitest run` | clean, 8 tests pass |
| Playwright (11 specs) | all pass; `m5-findings.spec.ts` covers scan, evidence timeline, mitigations, consent, Docker campaign (confirmed, minimised), fix verification, matrix, CWE explorer, HTML export. `m4-research` flaked once on a timing assertion (now given a 20 s window) and passed on re-runs. |

The one-run Docker campaign log (abridged): `#1 explore: Crash — SIGSEGV … corrupted code pointer (same defect class)` → `reproduced with 40 bytes of 'A'` → 24 minimisation runs (shorter inputs exit cleanly or crash in `main` with a different signature and are rejected) → `#26 minimized: Crash (same defect class)` → `#27 patched: CleanExit` → `verdict Confirmed: reproduced on the original build; patched build Fixed`.

## 4. UI verification

Screenshots from the E2E run (`target/e2e-screenshots/m5-*.png`):

1. Finding detail with root cause, provenance `argv:1` and the exploitability statement.
2. Campaign consent dialog: builds, provider, limits, "networking disabled".
3. Campaign card with every attempt, matches and the minimised input.
4. Fix verification "Fixed".
5. Mitigation Matrix.
6. CWE Explorer.

To verify manually:

1. Import `tests/fixtures/vuln/v_stack` and `v_stack_fixed`.
2. Open **Findings** (activity bar) and click **Scan for weaknesses**.
3. Open the finding and go to **Reproduction**. Choose *Docker*, choose *Patched build: v_stack_fixed*, click **Validate…** and approve.

## 5. Remaining limitations

* The detectors are intraprocedural heuristics with two-level provenance. Pointers kept in memory are not tracked for lifetime errors, and array extents are estimated from the frame layout. -O2 builds lose some patterns (2 of 13 fixtures).
* Validation feeds `argv` or stdin to the original program. Concurrency, file-system races, multi-step protocols and owned-service protocol state machines (5.3) are not modelled; such findings end as `inconclusive`. A bounded protocol harness is the next step.
* Statically linked sanitizer runtimes hide libc calls from the static detectors. Scan the release build and triage the sanitizer build; the two are correlated.
* The Windows guest agent (and therefore validation of PE binaries) has still not been exercised on a Windows guest.
* Fix verification needs a patched build in the project, such as a rebuilt binary or a VAST ETHER patch exported and re-imported.

## 6. Migration notes

* Project schema 5 → 6: the empty `vuln_records` table is created on open; older versions refuse schema-6 files as newer.
* Layout version 8: saved layouts fall back to the default once.
* New command names are additive; existing commands are unchanged. `RunRequest` gained `library` earlier; the runner change for sanitizer builds is internal.

## 7. Integration contract for M6 (knowledge base)

* Findings (`ve.finding/1`) and campaigns (`ve.validation/1`) are stored as JSON in `vuln_records`, keyed by fingerprint and binary id. M6 can index them as nodes linked to functions (`location.function_entry`), binaries (`binary.sha256`), runs (`evidence.run_id`, `reproductions.run_id`) and CWE ids.
* `ve.correlation` evidence already links findings across builds by function and defect family. M6 can generalise this to cross-project links.
* `vuln.report` JSON (`ve.vuln-report/1`) is the export format for external tooling.
