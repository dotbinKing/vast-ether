# Vulnerability research (M5)

VAST ETHER's vulnerability research covers **finding weaknesses in binaries you are allowed to analyse, collecting evidence for them and safely reproducing them**. It does not build exploits, chain mitigation bypasses, generate ROP/BROP payloads or probe other systems.

```
static scan ──▶ finding (ve.finding/1) ◀── crash / sanitizer triage of isolated runs
                    │                                  ▲
                    ├── mitigation matrix (static + runtime, caveats)
                    ▼                                  │
             validation campaign (ve.validation/1): hypothesis → isolated test → observation
                    → classification → revised hypothesis → minimised input → patched-build run
                    ▼
             report (JSON / Markdown / HTML)
```

Crate: `crates/ve-vuln` (`model`, `merge`, `detect`, `triage`, `mitigations`, `validate`, `report`). Services: `crates/ve-services/src/vuln.rs`. UI: `apps/desktop/src/views/FindingsViews.tsx`.

## Finding model `ve.finding/1`

| Field | Meaning |
|---|---|
| `id`, `fingerprint` | `F-<10 hex>`, derived from SHA-256 over (schema, binary SHA-256, class family, function entry or address). Same fingerprint = same finding. |
| `class`, `title`, `cwe[]` | Normalised weakness class (19 classes) with its primary CWE plus related CWEs (e.g. 121 + 120). |
| `severity`, `status` | `info…critical`; `open`, `confirmed`, `not_reproduced`, `inconclusive`, `invalid`, `fixed`, `false_positive`, `accepted_risk`. |
| `binary` | `{binary_id, name, sha256}` of the affected build. |
| `location` | Function, entry, sink address, related addresses (`free` site, `check` site, builder call). |
| `root_cause`, `impact`, `remediation`, `limitations[]` | Plain-language text, written by the detector or adapter. |
| `input_provenance[]` | `argv:<k>`, `argv`, `stdin`, `file`, `network`, `environment`, `parsed`, `parameter` with detail and address. |
| `evidence[]` | `{kind, source, summary, address?, run_id?, event_seq?, data}`. Kinds: `static_pattern`, `dataflow`, `taint`, `symbolic`, `runtime_trace`, `crash`, `sanitizer`, `mitigation`, `reproduction`, `manual`. |
| `hypotheses[]`, `reproductions[]` | From validation campaigns (`Hypothesis`, `Reproduction` with run id, build, role, test case, outcome, crash signature, match). |
| `mitigations[]` | `MitigationObservation`s relevant to the class: `{id, name, state: declared/observed/absent/unknown/not_applicable, source, evidence[], caveat}`. |
| `confidence` | `{level, score, rationale[]}` (see below). |
| `exploitability` | Always `not_assessed`. |

**De-duplication** (`merge::merge_into`): findings with the same fingerprint are merged. Evidence (by kind/source/address/run/event/summary), detectors, CWEs, provenance, limitations, hypotheses and reproductions are united. The more specific class wins (a sanitizer's "heap overflow" over a static "out-of-bounds write"). Analyst status and notes are kept. Findings in *different builds* of a program (e.g. an ASan build and the release build) are not merged. `vuln.triage` cross-references them instead (`ve.correlation` evidence on both).

**Confidence** (`merge::assess`): the detector's own estimate, raised to ≥ 0.9 by a sanitizer report and ≥ 0.95 by a matching reproduction in isolation, ≥ 0.7 by a crash in the function, +0.1 for a second independent evidence kind. It is capped at 0.5 for `not_reproduced` and 0.1 for `false_positive`/`invalid`. Levels: high ≥ 0.8, medium ≥ 0.5.

## Static detectors (`detect`)

The detectors run on the decompiler's analysis form (`ve_decompile::lower_function`: HIR blocks with terminators, variables with kinds — stack scalars, stack buffers with sizes, parameters, globals). Input provenance follows callers two levels deep (`argv[k]` in `main`, input functions writing a variable, parsed values).

| Detector | Classes | Pattern |
|---|---|---|
| `ve.detector.bounds` | stack/heap overflow, OOB write/read, unsafe API | `strcpy`/`strcat`/`sprintf("%s")`/`gets` into a buffer of known size. `memcpy`/`read`/`fgets`/… with a constant length larger than the buffer, or a length from `strlen(src)`. Indices from parameters/input without a range check. |
| `ve.detector.format` | format string | printf family (including `__*_chk`) whose format is not a literal. Skips translated literals (`gettext`) and `v*printf` wrappers that forward their own parameter. |
| `ve.detector.lifetime` | use after free, double free | Per-function may/must analysis of freed pointers (copies follow, reassignment ends the state, NULL comparisons are not uses). |
| `ve.detector.alloc_size` | integer overflow (CWE-190/680) | `malloc`/`realloc`/`HeapAlloc`/… sizes from `*`/`<<`/`+` of unchecked values. 32-bit arithmetic: high; 64-bit: low. |
| `ve.detector.untrusted_length` | untrusted length (CWE-130) | Copy or allocation sizes written by `fread`/`read`/`recv`/`scanf` or parsed by `atoi`/`strtol`, without a constant bound check. |
| `ve.detector.uninit` | uninitialised use | Locals assigned on some paths but read on a path where they are not (must-defined analysis). |
| `ve.detector.toctou` | TOCTOU | `access`/`stat`/`lstat`/`GetFileAttributes` followed by `open`/`fopen`/`unlink`/`CreateFile`/… of the same path. |
| `ve.detector.command` | command injection | `system`/`popen`/`WinExec`/`ShellExecute`/`CreateProcess`/`execl("…sh", "-c", …)` with a command built by `sprintf`/`strcat` from non-constant data. |
| `ve.detector.credential` | hard-coded credential | `strcmp`/`memcmp`/… against a constant that looks like a secret (shape and names). |
| `ve.detector.race` | race | Thread start routines (`pthread_create`, `CreateThread`) writing globals without taking a lock. |
| `ve.detector.unchecked_return` | unchecked return (CWE-252/273), NULL dereference (CWE-476/690) | Results of `setuid`/`setgid`/`seteuid`/`setres*id`/`initgroups`/`chroot` discarded or never compared; pointers from `malloc`/`calloc`/`realloc`/`strdup`/`HeapAlloc`/… written through or passed as destination to `memcpy`/`strcpy`/`fgets`/… without a NULL check. |
| `ve.detector.weak_random` | insecure random (CWE-338) | `rand`/`random`/`drand48` (high when seeded with `srand(time())`/`getpid()`) in a function — or a caller — whose strings or name mention tokens, passwords, keys, salts, sessions. |
| `ve.detector.weak_crypto` | weak crypto (CWE-327/328) | OpenSSL `MD4/MD5/SHA1/DES/RC4`, `EVP_*` ECB; CryptoAPI `CryptCreateHash` with `CALG_MD5/MD4/SHA1`, `CryptDeriveKey`/`CryptGenKey` with `CALG_RC4/RC2/DES/3DES`; CNG `BCryptOpenAlgorithmProvider("MD5"/"SHA1"/"RC4"/"DES")`. Medium in a password/secret context, otherwise low. |
| `ve.detector.permissions` | insecure permissions (CWE-732) | `chmod`/`mkdir`/`creat`/`open(…O_CREAT…)`/`fchmodat` with a world-writable constant mode; `umask` that leaves group/world write. |
| `ve.detector.temp_file` | insecure temporary file (CWE-377) | `mktemp`/`tmpnam`/`tempnam`/`_mktemp` (name chosen, file opened later). |
| `ve.detector.path_traversal` | path traversal (CWE-22) | `fopen`/`open`/`CreateFile`/`unlink`/… of a path built by `sprintf`/`snprintf`/`strcat`/`PathCombine` from a parameter or input, with no `..`/separator check (`strstr`, `strchr`, …) or canonicalisation (`realpath`, `GetFullPathName`) in the function. |
| `ve.detector.search_path` | uncontrolled search path (CWE-427) | `LoadLibrary("name.dll")` by bare name (not a KnownDLL), or `LoadLibraryEx` without a `LOAD_LIBRARY_SEARCH_*` flag. |
| `ve.detector.off_by_one` | off-by-one (CWE-193) | `read`/`recv`/`fread`/`ReadFile` that may fill the whole (8-byte aligned) stack buffer, followed by `buf[result] = 0` without an upper-bound check. |
| `ve.detector.termination` | missing terminator (CWE-170) | `strncpy`/`wcsncpy` with the full buffer size and no later write of the last byte. |

Since 0.6.1 the decompiler also resolves `mov rax, [import slot]; call rax` (MinGW and MSVC debug builds), so detectors see Windows API calls by name in more PE files.

"A check" means a branch that compares the variable (or one it is computed from) with a constant in a block from which the use is reachable. The detectors are heuristics and say so in `limitations`.

**Measured accuracy** (`crates/ve-vuln/tests/detectors.rs`, 20 vulnerable programs and their fixed versions in `tests/fixtures/vuln`; 21 expected defects):

| Build | True positives | False negatives | False positives on fixed builds | Other findings |
|---|---|---|---|---|
| gcc -O0 | 21 / 21 | 0 | 0 | 0 (the two `v_unchecked` defects count each other as “other”) |
| gcc -O2 | 18 / 21 | 3 (uninitialised local kept in a register, length field, allocation inlined into the copy) | — | 2 |
| mingw PE -O0 (6 programs) | 6 / 6 | 0 | 0 | 0 |

On system binaries (`/usr/bin/ls`: 280 functions, 6 findings; `gzip`: 140 functions, 5 findings) the remaining findings are mostly heuristic hits that need review. That is why static findings start at low/medium confidence.

## Deep search (`ve.deep`)

`crates/ve-vuln/src/deep` walks through the program function by function with symbolic values: registers, stack, heap blocks and globals with exact bounds, conditions of the way so far, known bits, order of values. Calls are followed into the program's own functions (each with its own step budget); library functions are modelled (`known.rs`). A finding names the way that leads there.

Besides memory errors, integer errors, format strings and uninitialised values it reports: division by zero, invalid free, memory and resource leaks, dangling pointers to the stack, unsafe signal handlers, uncontrolled recursion, external control of settings, writes in front of a block, command injection, unchecked reads and unchecked impersonation. Confidence is lowered on long ways, for guessed sizes, and where the size of a block is calculated separately. The same cause is reported once.

**Measured** with `examples/scan`:

| | 1.4.0 | 1.5.0 |
|---|---|---|
| Juliet C (NIST), 1504 tests, found with confidence ≥ 0.5 (shown in the list) | 665 (44 %) | 770 (51 %) |
| the same with hints (≥ 0.3) | 721 (48 %) | 878 (58 %) |
| reports on the repaired variants, ≥ 0.5 | 43 | 56, most of them true statements about something else than the test is about |
| 20 mature Linux and Windows programs, findings ≥ 0.5 (used while tuning) | 428 | 43 |
| 40 other programs, never looked at before | 761 | 72 |

Some tests were assigned to the wrong kind of weakness in the figures of 1.4.0; both columns use the corrected assignment. A place where a program that never checks its memory leaves the check out counts as found when it is listed in the one finding for all of them. Not found yet: arithmetic that wraps without reaching memory, truncated numbers, loops whose end comes from outside, leaks through globals, floating-point errors. `tests/deep.rs` holds one small function per kind and the repaired program, which must stay clean.

## Crash and sanitizer triage (`triage`)

`vuln.triage {run_id}` reads a sealed run's events. Parsed diagnostics:

* **AddressSanitizer:** heap/stack/global buffer overflow, use after free/return/scope, double free, bad free, SEGV, allocation-size errors, LeakSanitizer.
* **MemorySanitizer**, **ThreadSanitizer**.
* **UndefinedBehaviorSanitizer:** integer overflow, out-of-bounds index, insufficient object space, null pointer, dynamic type mismatch (type confusion), invalid values, shifts, division by zero.
* **glibc:** allocator aborts (double free, corrupted sizes, invalid next size), `*** stack smashing detected ***`, `*** buffer overflow detected ***`.

The first user frame (not the sanitizer runtime or libc) gives the function. A plain crash is classified from the signal, the fault address and the instruction at the static pc:

* a faulting `ret`, or a pc outside any code, is a stack-based overflow (corrupted return address / code pointer);
* an access near zero is a NULL dereference;
* `SIGFPE` is a crash with CWE-369;
* everything else is an unclassified crash.

The result is an `Observation` `{outcome, signature, reports, exit_code, signal, static_pc, fault_address, event_seq, summary, stderr_tail, stdout_head}` and, for crashes and reports, a finding with `crash` or `sanitizer` evidence linked to the run and event.

Sanitizer builds reserve large virtual ranges: for samples that contain `__asan_init`/`__msan_init`/`__tsan_init`, the agent's address-space rlimit is lifted in container and VM providers (the provider's memory limit still applies). The run plan says so.

## Mitigation matrix (`mitigations`, `ve.mitigations/1`)

* **PE:** the existing PE metadata assessment (ASLR with its high-entropy and relocation evidence, DEP, CFG, SafeSEH, /GS, CET shadow stack), declared vs effective.
* **ELF:** PIE (ET_DYN + PT_INTERP), NX (PT_GNU_STACK), RELRO partial/full (PT_GNU_RELRO + BIND_NOW), stack canaries (`__stack_chk_fail`), FORTIFY_SOURCE (`__*_chk`), CET (GNU property note: IBT/SHSTK).
* **Runtime:** `mitigation` events of the binary's runs (ASLR / relocation, executable stack, CFG, seccomp, no_new_privs) turn rows into `observed`, or into `absent` when a run shows them off.

Every row has a caveat. The matrix and every report carry the statement: *mitigations make some consequences of a defect harder to reach; they do not remove the defect; a present mitigation is not evidence that a finding is harmless, and an absent one is not evidence that it is exploitable; exploitability is not assessed.* Findings show only the rows relevant to their class (none for command injection or hard-coded credentials).

## Validation campaigns (`validate`, `ve.validation/1`)

```
prepare (plan + consent statement) ──▶ start (nonce) ──▶ worker thread:
  explore: test cases of the hypothesis, one isolated run each
     match ─▶ minimise (delta debugging on the payload, same crash signature)
           ─▶ re-run the minimised input (stability)
           ─▶ run it against the patched build (fixed / still vulnerable / new crash)
     crash with another signature ─▶ revised hypothesis H2, keep exploring
     queue empty ─▶ not reproduced, or inconclusive if other crashes occurred
```

* **Test cases** are derived from the class, the input channel (provenance) and the evidence (buffer size, byte constants the function compares input with):
  * long `A` strings at buffer size + 8, 2·size + 16, 256, 1024, 4096 bytes;
  * edge-case indices and counts (`0x10000001`, `4294967295`, `-1`, …);
  * length fields followed by data;
  * branch constants with padding (lifetime errors);
  * read-only format specifiers (`%p`, `%s`) with a marker;
  * a harmless `; echo VE_PROBE_7f3a` for command injection.

  Payloads that write memory on purpose (`%n`) or take control of execution are never generated.
* **Classes not testable with single runs of the original binary** (uninitialised use, TOCTOU, races, hard-coded credentials, type confusion, leaks) end as `inconclusive` with the reason. Findings without an input channel end as `invalid`.
* **Matching:**
  * Memory-safety classes: same defect family and function (or a crash in the affected function).
  * Format string: specifiers replaced by values in the output, or a crash.
  * Command injection: the marker printed by the echo.
* **Budget:** `max_attempts` (default 40, at most 200), `max_minimize_attempts` (24), `max_seconds` (600), `run_timeout_s` (20), `max_input_bytes` (8192).
* **Scope:** the SHA-256 of every build the campaign may run, the provider, `network: none`. Each run's plan is checked against the scope before it starts; a deviation stops the campaign.
* **Authorization:**
  * Providers without isolation (`local_debug`) are refused.
  * One explicit consent covers the bounded campaign: the statement names the builds, the provider, the limits and the test inputs, and the nonce expires after 10 minutes.
  * The campaign starts each run with that run's own consent nonce. Each run has its normal manifest and audit trail.
* **Verdicts** (`confirmed`, `not_reproduced`, `inconclusive`, `invalid`) become the finding's status (except `false_positive`/`accepted_risk`). Attempts become reproductions. Matching runs add `crash`/`sanitizer` evidence, and the campaign adds a `reproduction` evidence item.

## Commands

See [API.md](API.md#vulnerability-research-m5): `vuln.detectors`, `vuln.scan`, `vuln.findings`, `vuln.finding.get`, `vuln.finding.update`, `vuln.triage`, `vuln.mitigations`, `vuln.cwe`, `vuln.validate.prepare`, `vuln.validate.start`, `vuln.validate.status`, `vuln.validate.cancel`, `vuln.campaigns`, `vuln.report`.

## UI

* **Findings Workbench:** list with severity, status, CWE and evidence-kind dots; scan; status filter; project/binary scope; report export. Detail tabs:
  * *Overview:* root cause, impact, remediation, provenance, confidence reasons, limitations, triage (status, severity, notes, manual evidence).
  * *Evidence timeline:* links to code, runs and events.
  * *Reproduction:* provider and patched build, consent dialog, campaigns with every attempt.
  * *Fix verification.*
  * *Mitigations.*
* **Mitigation Matrix:** per binary, with gaps, runtime observations and caveats.
* **CWE Explorer:** catalogue, counts, findings per CWE.
* **Behavior panel → Triage:** turns the selected run's crash or sanitizer report into a finding.

## Limitations

* The static detectors are intraprocedural heuristics with shallow interprocedural provenance. Pointers stored in memory are not tracked by the lifetime analysis. Array extents are estimated from the frame layout.
* Validation runs the original binary with generated inputs. It cannot drive concurrency, file-system races or multi-step protocols; such findings stay `inconclusive`. Protocol state machines for owned services are not modelled yet.
* Statically linked sanitizer runtimes hide `malloc`/`memcpy` behind interceptors, so static detectors find less in sanitizer builds. Use the release build for scanning and the sanitizer build for triage; `vuln.triage` correlates the two.
* Windows validation depends on the (not yet exercised) Windows guest agent.
