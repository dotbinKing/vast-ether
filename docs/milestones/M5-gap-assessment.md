# M5 gap assessment — Vulnerability Research & Security Analysis

Baseline: v0.4.0-alpha.3 (M1–M4 + usability releases). Assessed 2026-11-28.

| Requirement | Existing code | Missing | Dependencies |
|---|---|---|---|
| 5.1 Finding / Evidence / Hypothesis / Reproduction / MitigationObservation / ConfidenceAssessment | Research records (`ve-project` schema 5, JSON bodies), provenance labels in `ve-dataflow`, ATT&CK-annotated behaviors (`ve-runtime::behavior`) | Versioned `ve.finding/1` model, CWE mapping, fingerprints, de-duplication that keeps independent evidence | new crate `ve-vuln` |
| Persistence | SQLite project, migrations 1–5, content digest | Schema 6: `findings`, `validation_campaigns`; digest coverage | `ve-project` |
| 5.2 Memory-safety detectors | Decompiler HIR (`ve-decompile`: stack buffers with sizes, calls with arguments, variables), dataflow (SSA, reaching definitions), taint, symex | Analysis-facing lowering API; detectors for stack/heap overflow, OOB, UAF, double free, integer overflow in sizes, uninitialised use; type confusion only via sanitizer | `ve-decompile`, `ve-vuln` |
| Sanitizers / crash reports | Runtime `exception` events (signal, fault address, pc), `output` events (stderr), coverage | Parsers for ASan / UBSan / MSan / glibc aborts, crash classification, correlation with static findings | `ve-vuln`, `ve-runtime` traces |
| 5.3 Logic / protocol / concurrency | Imports, strings, decompiler calls | Format string, command injection (input validation), untrusted length (unsafe deserialisation of length fields), hard-coded credentials (auth inconsistency), TOCTOU, thread races; bounded stdin protocol harness | `ve-vuln` |
| 5.4 Mitigation assessment | PE: `meta::Mitigation` (ASLR, DEP, CFG, SafeSEH, GS, CET; declared/observed/effective); runtime `mitigation` events (Linux + Windows) | ELF hardening (PIE, NX, RELRO, BIND_NOW, canary, FORTIFY, CET properties), matrix combining static + runtime evidence, caveats, explicit "exploitability not assessed" | `ve-vuln`, `ve-loader-pe` |
| 5.5 Validation loop | Consent-gated isolated runs (`ve-runtime`: Docker/Podman/bwrap/WSL/VM), replay, trace digests, audit | Campaigns (hypothesis → test case → observation → classification → revision), bounded attempts and budgets, authorization scope, delta-debugging minimisation, patched-build re-runs, verdicts | `ve-services`, `ve-runtime` |
| 5.6 UI and reports | Docking workspace, timeline, behavior panel, knowledge base | Findings Workbench, Evidence Timeline, Mitigation Matrix, CWE Explorer, Reproduction Status, Fix Verification; JSON/Markdown/HTML export | `apps/desktop` |
| Tests | Fixture corpora (ELF/PE, runtime, research), Docker runtime tests, Playwright | Vulnerable + fixed synthetic programs, FP/FN measurement, trace → crash → patched verification, no-network/no-exploit checks | fixtures |

Out of scope by the milestone definition: exploit construction, mitigation bypass chains, ROP/BROP payloads, probing of third-party systems. Validation runs only target binaries of the open project, only in isolated providers with networking disabled, after one explicit consent for the bounded campaign.
