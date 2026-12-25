# Support matrix (1.3.0)

| Area | Supported | Notes |
|---|---|---|
| Host OS | **Windows 10 1809+ / 11 x64** (primary), Linux x64 (Ubuntu 22.04+, Debian 12, Fedora 39+) | macOS builds compile but are not tested or shipped |
| Display | 100–250 % Windows scaling (per-monitor DPI via WebView2), several monitors | Interface scale 85–150 % on top |
| Input formats | PE32 and PE32+ (EXE, DLL, SYS), ELF32 and ELF64 (executables, PIE, shared objects); x86 and x86-64 | ARM, AArch64 and MIPS ELF files are recognised and listed, but not disassembled. The assembler for patches covers 64-bit code; 32-bit code is patched with bytes, NOPs or inverted branches. PE header editing covers PE32+ |
| 32-bit code | disassembly, CFG, call graph, IR (`ve.lift.x86/1`), pseudocode with stack parameters (cdecl, stdcall incl. `ret n`), PLT stubs of i386 PIC (`jmp [ebx+off]`), `main` of stripped programs | fastcall/thiscall register arguments appear as registers |
| Debug info | PDB from local folders (never downloaded), ELF symbols, DWARF names | |
| Own machines | Windows 10 1703–11 (from Microsoft's files, without a desktop shell) and Ubuntu 24.04, 64- and 32-bit programs; through KVM, the Windows Hypervisor Platform, VirtualBox or the built-in emulation | Set up with one click; about 1 GB. No .NET, no Store, no full desktop. Network access only through VirtualBox and only when a run allows it |
| Input Testing, following an input | in the own machines (KVM, Windows Hypervisor Platform and built-in emulation for runs; the built-in emulation for coverage and snapshots) | Files, standard input, arguments, TCP and UDP servers, exported functions of libraries |
| Function Emulation | x86 and x86-64, ELF and PE | No AVX; exceptions of the program are not followed |
| Dynamic analysis | **Windows Sandbox** (Windows programs; Windows 10/11 Pro, Enterprise, Education; no setup), Docker / Podman (Linux guests), bubblewrap (Linux), WSL2, Hyper-V, QEMU, VirtualBox, VMware (Windows or Linux guests with ve-agent), external VM runners (`*.toml`) | Each is optional; the Launcher shows what is available |
| Solver | Bundled Z3 4.x (Windows), or any SMT-LIB2 solver configured in Settings | Without a solver, queries report `unknown` |
| Plugins | Protocol `ve.plugin/1`, API 1.2; any language; Windows and Linux entry points | OS sandbox: Linux (namespaces, Landlock ≥ 5.13); Windows AppContainer opt-in, experimental |
| Remote workers | `vether worker-serve` (HTTP), command workers (WSL, SSH, docker exec) | TLS via reverse proxy |
| Projects | Schema 1–6 open (migrated on save); newer schemas are refused | |
| Accounts | Standard user (no administrator rights needed); per-user configuration | Machine policy requires an administrator to install |
| Network | None by default | Remotes, update checks and plugins with `network` only on explicit user action |

## Verified for this release

| Check | Where | Result |
|---|---|---|
| Rust tests (workspace) | Linux container | all pass |
| UI end-to-end (27 scenarios, Chromium) | Linux, against the real core, runs in the own Linux machine | pass |
| Own machines: setup, runs, debugger, Input Testing for Windows and Linux programs | Linux, built-in emulation | pass |
| Linux machine as a disc, address from the network | BIOS start in QEMU, built-in emulation | pass |
| Windows build | cross-compiled (x86_64-pc-windows-gnu), started under Wine | see the release notes |
| VirtualBox, Windows Hypervisor Platform, download of Windows, real Windows hardware | **not executed in this environment** | see the release checklist |
