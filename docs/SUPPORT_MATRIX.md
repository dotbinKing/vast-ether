# Support matrix (0.8.0-alpha.1)

| Area | Supported | Notes |
|---|---|---|
| Host OS | **Windows 10 1809+ / 11 x64** (primary), Linux x64 (Ubuntu 22.04+, Debian 12, Fedora 39+) | macOS builds compile but are not tested or shipped |
| Display | 100–250 % Windows scaling (per-monitor DPI via WebView2), several monitors | Interface scale 85–150 % on top |
| Input formats | PE32+ (EXE, DLL, SYS), ELF64; x86-64 | PE32/ELF32 and ARM are recognised but not analysed |
| Debug info | PDB from local folders (never downloaded), ELF symbols, DWARF names | |
| Dynamic analysis | Docker / Podman (Linux guests), bubblewrap (Linux), WSL2, Hyper-V (Windows guests with ve-agent), external VM runners (`*.toml`) | Each is optional; the Launcher shows what is available |
| Solver | Bundled Z3 4.x (Windows), or any SMT-LIB2 solver configured in Settings | Without a solver, queries report `unknown` |
| Plugins | Protocol `ve.plugin/1`, API 1.0; any language; Windows and Linux entry points | OS sandbox: Linux (namespaces, Landlock ≥ 5.13); Windows AppContainer opt-in, experimental |
| Remote workers | `vether worker-serve` (HTTP), command workers (WSL, SSH, docker exec) | TLS via reverse proxy |
| Projects | Schema 1–6 open (migrated on save); newer schemas are refused | |
| Accounts | Standard user (no administrator rights needed); per-user configuration | Machine policy requires an administrator to install |
| Network | None by default | Remotes, update checks and plugins with `network` only on explicit user action |

## Verified for this release

| Check | Where | Result |
|---|---|---|
| Rust tests (workspace) | Linux container | all pass |
| Windows build and Clippy of core, services, CLI, plugins | cross-compiled (x86_64-pc-windows-gnu) | clean |
| UI end-to-end (16 scenarios, Chromium) | Linux, against the real core | pass |
| Windows installer build | cross-built with NSIS | built, checksums verified on Windows |
| Native Windows run (installer, DPI, multi-monitor, restricted account) | **not executed in this environment** | see the release checklist |
