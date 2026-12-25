# Threat model

Scope: VAST ETHER 0.8 desktop (Windows primary, Linux secondary), the `vether` CLI, the development bridge, plugins, remote workers and exchanges, and the update and release chain. Method: assets → trust boundaries → threats per boundary (STRIDE) → mitigations → residual risk.

## Assets

1. The analyst's machine and account.
2. Analysed samples. They may be malware, or confidential binaries of the user's organisation.
3. Projects and results: notes, findings, knowledge graph, experiment data.
4. Secrets: remote tokens and plugin signing keys (the latter held by publishers).
5. The integrity of results, so that reports and findings can be trusted.

## Trust boundaries

```
 untrusted input files ──▶ [B1 parsers/analysis in core] ──▶ project data
 untrusted guest code  ──▶ [B2 VM/container boundary, ve-agent] ──▶ traces
 third-party plugins   ──▶ [B3 plugin process + protocol] ──▶ annotations/findings
 remote machines       ──▶ [B4 HTTP worker / exchange protocol] ──▶ metrics, bundles
 shared files          ──▶ [B5 project files, bundles, .vplugin, policy, update manifests]
 rendered reports      ──▶ [B6 HTML in browsers / the WebView]
 release artifacts     ──▶ [B7 build, signing, distribution, updates]
 local web page        ──▶ [B8 development bridge (vether serve)]
```

## Threats and mitigations

| # | Boundary | Threat | Mitigation | Residual risk |
|---|---|---|---|---|
| T1 | B1 | Malformed ELF/PE triggers memory corruption or a denial of service in parsers | Rust (memory-safe); bounds-checked readers; size and count limits (`ResourceLimits`); fuzz targets (`fuzz/`); jobs with deadlines and cancellation; panics are caught per job | Logic bugs leading to wrong analysis; resource use up to the configured limits |
| T2 | B1 | Analysis executes sample code | Samples are never executed on the host without isolation. Static analysis, symbolic execution, emulation and the deobfuscator (string decoders interpreted in the IR evaluator under a step budget, no I/O, no system calls) interpret the code; dynamic analysis runs only through isolated providers (Docker/Podman/bubblewrap/WSL/Hyper-V/external VMs) after explicit consent | A misconfigured provider. The consent dialog shows the isolation level. |
| T3 | B2 | Guest escapes the VM or container, or the agent protocol is abused | Agent protocol is versioned and size-limited; the host validates every message; runs have budgets; snapshots are restored; network is off by default. Combinations add a second, independent boundary inside a Linux VM or WSL2 (bubblewrap/Docker/Podman with no network, read-only system, limits, no capabilities); the launcher recommends the strongest available option and never picks local execution on its own | Escapes through hypervisor or container-runtime vulnerabilities (outside our control); a combination is only as strong as its outer VM against a kernel exploit plus a hypervisor escape |
| T3b | B2 | A sample in the built-in sandbox attacks the computer it shares the kernel with | Windows AppContainer made for the run: its own SID without any rights to user files, registry of the user, other processes or devices; no capability (or only `internetClient`, chosen per run); clean environment; handle list instead of inheritance; job object with memory and process limits that ends everything; network checked from inside before the start (fail closed); SID, profile and folder deleted afterwards. A machine of its own is preferred whenever it is set up; Claude Code never chooses the sandbox by itself | Weaknesses of the Windows kernel, and what every AppContainer may read (Windows, installed programs). For malware the Windows machine is recommended |
| T3a | B7 | Installing virtualization software pulls something malicious | Installation only on explicit confirmation (`confirm: true`), only through official channels (winget package ids, `wsl --install`, Windows features, distribution package managers, Homebrew), never from a URL VAST ETHER downloads itself; every command is shown first and audited | Compromise of the official package source |
| T4 | B3 | Malicious or buggy plugin crashes, hangs or floods the host | A separate process per call; time limit and kill; memory limit (Job Object / `RLIMIT_DATA`); 4 MiB reply cap; strict output validation; auto-disable after 3 faults | — |
| T5 | B3 | Plugin exfiltrates data or reads files | The host only sends data the grants allow; sensitive permissions are never silently granted; signatures and trust prompts; policy can forbid untrusted plugins or restrict signers; every action is audited | Linux: network namespace + Landlock enforce `network`/`filesystem_read` (verified by tests). Windows: AppContainer only when enabled by policy (experimental, not yet run on Windows hardware); otherwise plugins run with the user's rights. `require_os_sandbox` lets policy refuse unconfined runs. |
| T6 | B5 | Tampered plugin package or downgrade attack | SHA-256 per file plus a package digest; Ed25519 signature; path validation (no `..`, absolute paths, reserved names or symlinks); downgrades refused unless explicitly allowed | Compromise of a publisher's signing key |
| T7 | B4 | Remote worker returns forged results or steals samples | Workers are registered only by the user; bearer tokens (DPAPI-encrypted at rest); results carry environment fingerprints and digests, and reproducibility checks flag differences; policy can require HTTPS and restrict hosts or disable remotes | A worker you trust can lie; the reference servers speak plain HTTP (use TLS via a reverse proxy) |
| T8 | B4/B5 | Malicious experiment or project bundle | Checksums verified before import; schema and size limits; embedded files written under content-hash names only; projects verified (SQLite integrity + content digest) | — |
| T9 | B5 | Bundle confidentiality on sharing | Privacy options (exclude binaries, notes, runs, history; redact paths and the user name); optional Argon2id + XChaCha20-Poly1305 encryption with authenticated metadata; policy can require encryption and forbid binaries | Weak passphrases (at least 10 characters enforced) |
| T10 | B5 | Policy tampering or typo weakens restrictions | Machine policy path is writable only by administrators; unknown fields are rejected; an **invalid policy locks down** instead of failing open; the active policy is recorded in the audit log | A local administrator can change policy (by design) |
| T11 | B6 | Script injection through names, strings or notes in HTML reports | All values HTML-escaped; reports carry a CSP (`default-src 'none'`) and contain no scripts | — |
| T12 | B6 | WebView compromise through rendered data | React escapes output; Tauri capabilities are minimal (no shell, HTTP or filesystem plugins); one command bridge with argument validation in Rust | WebView engine vulnerabilities |
| T13 | B8 | A web page abuses the local bridge | Random bearer token (or a fixed test token); loopback bind; CORS restricted; intended for development only | Running the bridge with a known token on a shared machine |
| T14 | B7 | Supply chain: compromised dependency or build | Lockfiles (Cargo.lock, pnpm-lock); reproducible build script; SHA256SUMS; code-signing hook (`VE_SIGN_CMD`); third-party licences listed | **Release binaries are unsigned until a certificate is configured**; dependency compromise upstream |
| T15 | B7 | Malicious update | No automatic updates. `update.check` accepts only Ed25519-signed `ve.update/1` manifests from keys in policy, never installs, and tells the user to compare SHA-256 | No release key is shipped yet: update checks fail until an organisation configures one |
| T16 | All | Repudiation: who installed or exported what? | Hash-chained audit log; deletion leaves a checkpoint | A local administrator can delete the file (the deletion is detectable) |
| T17 | All | Secrets in logs, crash reports or exports | Tokens are never returned to the UI or logged; crash reports contain no project data and are opt-in and local; data export excludes `secrets.json` | — |

## Extensions, updates and Claude Code

| Threat | Mitigation |
|---|---|
| A tampered or substituted extension | SHA-256 from the index, Ed25519 signatures, signed-update continuity (same key), and one confirmation that lists every package, permission and signer. |
| A tampered application update | The setup's SHA-256 must be listed in the release's `SHA256SUMS`; with `SHA256SUMS.sig` the list must be signed by the built-in publisher key; it is hashed again right before it starts. Unsigned updates need an explicit confirmation. Updates come only from `github.com/dotbinKing/vast-ether`. |
| A program under test attacks the host | Tests and runs in VAST ETHER's own machines have no network device; the machine sees only its own disc, a copy of the program and the agent channel; its files are thrown away after the run. The emulator process holds no rights beyond the user's. An escape from the hypervisor or emulator stays a residual risk. |
| Files for the own machines are replaced on the way | Files come only from Microsoft's and Ubuntu's own servers. The release lists and Linux packages are fetched over TLS, and every Linux package has to match the SHA-256 of the list. The large Windows archive is asked for over TLS first; its parts carry checksums that are verified while unpacking. Residual risk: if Microsoft's file server offers no TLS, those checksums prove integrity, not origin. What is unpacked never runs outside a machine. |
| Another program uses the connection for Claude Code | Off by default. It listens on 127.0.0.1 only, asks for a random key that is new with every start and lies in the user's own data folder, and closes with the window. Every change Claude makes is in the audit log. |
| Text inside a program tells Claude what to do | The plugin's instructions declare names, strings and output of programs to be data. What could do harm is not offered: no run without isolation, no installation, no trust in plugins, no change of settings, no deletion of projects. |

## Review cadence

Revisit this model when a new boundary appears (a new provider, plugin hook, remote protocol or update channel) and before each release (see [RELEASE_CHECKLIST.md](RELEASE_CHECKLIST.md)).
