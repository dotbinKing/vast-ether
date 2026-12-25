# Security

## Threat model

Imported binaries and project files are **untrusted**. Goals: never execute input content, no crashes or uncontrolled resource use from manipulated input, no data leaving the machine.

## Measures

| Area | Measure |
|---|---|
| Execution | Input code never runs unprotected on the host. Static and symbolic engines interpret lifted IR (no I/O; intrinsics become unconstrained values); dynamic analysis runs only inside an isolation boundary (see below). Exported patched binaries are written as data and never run. Module permissions `network` and `process_execute` are never granted. |
| Parsers | Offsets and sizes from headers are checked against the file length and `ResourceLimits`; RVA arithmetic is checked (fuzzer finding fixed in M2). Malformed structures become diagnostics/anomalies; partial results instead of panics. |
| Limits | Max. file size, sections, symbols, instructions, functions, block size, sweep bytes; table-walk limits in the PE metadata parser (relocations, resources, runtime functions, TLS callbacks, debug entries); ingestion depth/count/size limits; decompression limit for project chunks. |
| Jobs | Worker threads with cancellation and deadlines; panics are caught and reported as errors; journal-based recovery re-verifies inputs by SHA-256. |
| Patching | Original inputs are immutable; export never overwrites the original input or the project and requires consent to replace an existing file; writes are atomic. |
| IPC | One Tauri command (`ve_invoke`), command allow-list (`CommandName`), strict request structs (`deny_unknown_fields`), size limits. No shell, HTTP or FS plugins. |
| Webview | Strict CSP, `freezePrototype`, no remote content, bundled fonts. |
| Themes | Declarative only; token grammar prevents CSS injection; validated in Rust and TypeScript. |
| Projects | Integrity verification (SQLite, blob hashes, content digest), atomic writes, schema version checks, selective export without binaries. |
| Development bridge | `vether serve` binds to 127.0.0.1, requires a token, restricted CORS, only `POST /invoke`, body ≤ 4 MiB. Not part of the desktop app. |
| Offline | No telemetry, no account, no automatic transfers. |

## Verified in M2

- Fuzzing with AddressSanitizer: `pe_meta`, `lift_x86`, `asm_x86`, `loaders`, `analysis` (see [docs/TESTING.md](docs/TESTING.md)); three findings fixed with regression tests.
- 13 malformed PE samples and per-byte mutation/truncation tests without panics.
- Manipulated projects (changed row, broken blob, foreign file, future schema) are rejected; schema-1 files migrate.
- IPC rejects unknown commands and fields.

## Open

- `cargo audit` / `cargo deny` against RustSec (planned in CI, not run here).
- Process isolation for third-party modules.
- Authenticode verification (presence is reported; signatures are not verified).
- Code signing of installers (needs a code-signing certificate).

## Dynamic analysis (M3)

Threat: a hostile sample executed for observation. Controls:

* **Samples never run unprotected on the host.** Providers with a machine or container only run host tools (container engine, hypervisor CLI); the built-in sandbox starts the program on this Windows inside an AppContainer with an identity of its own, no access to the user's files, a job that ends everything with the run, and the network closed unless the user opens it. The sample is transferred over the agent channel and hash-checked in the guest. Provider plans are tested to contain neither the sample path nor its hash.
* **Explicit per-run consent** bound to the plan digest (provider, isolation, host commands, policy). Local debug, which has no isolation, additionally requires `allow_host_execution` in the policy and an explicit trusted-program acknowledgement.
* **Network closed by default.** Enforced by the provider and verified from inside the boundary with canary connections before launch, failing closed.
* **Layered limits** (provider, agent Job Object or rlimits, host deadline), a fail-safe agent (kills the debuggee when the host disappears), and verified teardown.
* **Tamper evidence.** Hash-chained audit log, digest-verified immutable traces.
* **Residual risks:** containers, bubblewrap, the built-in sandbox and WSL2 share the host kernel (WSL2 also mounts host drives) and are labeled as weaker isolation. VM escapes are out of scope. The agent channel is not authenticated beyond the transport (stdio, Unix socket, host-only TCP, Hyper-V socket); keep agent TCP endpoints on host-only networks.

## Research engines (M4)

* Symbolic and concolic execution interpret `ve.ir/1`; nothing from the binary is executed. Concrete inputs are evaluated in the interpreter.
* The SMT solver is a separate local process (bundled Z3 or one configured by the user). It receives only SMT-LIB2 formulas, one process per query, and is killed after its timeout.
* Integers above 2⁵³ cross the IPC boundary as strings, so no model value is silently rounded.

## Windows installer

* Per-user installation without administrator rights; it writes only below `%LOCALAPPDATA%\Programs\VAST ETHER`, the Start menu, an optional desktop shortcut, `HKCU` (uninstall entry, `.vether` association, optional user `PATH`).
* Pre-release builds are not code-signed. Verify downloads against `SHA256SUMS`.
* Helper processes (solver, hypervisor and container tools) start without console windows (`CREATE_NO_WINDOW`).
* The webview runs with a strict CSP (`default-src 'self'`, no inline scripts, IPC only). Tauri's optional `freezePrototype` is **off**: freezing `Object.prototype` breaks d3/React Flow at start-up (assignment to `prototype.constructor`).

## Reporting vulnerabilities

Please report vulnerabilities **privately** through GitHub: open [github.com/dotbinKing/vast-ether/security](https://github.com/dotbinKing/vast-ether/security) and choose **Report a vulnerability**. Do not open a public issue for security problems. Include the version, the steps to reproduce and, if possible, a minimal sample. You will get an answer within 7 days.

Supported versions: the latest release only.
