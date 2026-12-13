<div align="center">

<img src="assets/logo.png" alt="VAST ETHER logo" width="148"/>

# VAST ETHER

### Reverse engineering and binary analysis studio — offline, isolated, explainable

<p>
  <a href="https://github.com/dotbinKing/vast-ether/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dotbinKing/vast-ether?include_prereleases&style=for-the-badge&label=release&color=9D7BFF&labelColor=0B0912"/></a>
  <a href="https://github.com/dotbinKing/vast-ether/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/dotbinKing/vast-ether/total?style=for-the-badge&label=downloads&color=B69CFF&labelColor=0B0912"/></a>
  <img alt="Status: 1.0 stable, free" src="https://img.shields.io/badge/status-1.0%20stable%20%C2%B7%20free-3FB950?style=for-the-badge&labelColor=0B0912"/>
  <a href="LICENSE"><img alt="License: PolyForm Noncommercial 1.0.0" src="https://img.shields.io/badge/license-PolyForm%20Noncommercial-C9C6DE?style=for-the-badge&labelColor=0B0912"/></a>
</p>

<p>
  <img alt="Windows 10/11 x64" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square&logo=windows&logoColor=white"/>
  <img alt="Linux" src="https://img.shields.io/badge/Linux-x86--64-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img alt="Rust" src="https://img.shields.io/badge/core-Rust-000000?style=flat-square&logo=rust&logoColor=white"/>
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white"/>
  <img alt="React" src="https://img.shields.io/badge/UI-React-149ECA?style=flat-square&logo=react&logoColor=white"/>
  <img alt="Z3" src="https://img.shields.io/badge/SMT-Z3-6E5BB8?style=flat-square"/>
  <img alt="MITRE ATT&CK" src="https://img.shields.io/badge/MITRE-ATT%26CK%20mapped-E8352B?style=flat-square"/>
  <img alt="Tests" src="https://img.shields.io/badge/tests-372%20Rust%20%C2%B7%2026%20Vitest%20%C2%B7%2023%20E2E-2EA043?style=flat-square"/>
  <img alt="Offline" src="https://img.shields.io/badge/offline--first-no%20telemetry-9D7BFF?style=flat-square"/>
</p>

<p>
  <a href="https://github.com/dotbinKing/vast-ether/releases/download/v1.0.1/VAST-ETHER_1.0.1_x64-setup.exe"><img alt="Download the installer" src="https://img.shields.io/badge/Download-Setup.exe%20(Windows)-9D7BFF?style=for-the-badge&logo=windows&logoColor=white&labelColor=1B1530"/></a>
  &nbsp;
  <a href="https://github.com/dotbinKing/vast-ether/releases/download/v1.0.1/VAST-ETHER_1.0.1_x64-portable.zip"><img alt="Download the portable build" src="https://img.shields.io/badge/Download-Portable%20.zip-B69CFF?style=for-the-badge&logo=files&logoColor=white&labelColor=1B1530"/></a>
</p>

<p>
  <a href="#overview"><b>Overview</b></a> ·
  <a href="#download"><b>Download</b></a> ·
  <a href="#whats-new-in-vast-ether-10"><b>What's new</b></a> ·
  <a href="#features"><b>Features</b></a> ·
  <a href="#screenshots"><b>Screenshots</b></a> ·
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#kernel-research"><b>Kernel research</b></a> ·
  <a href="#extensions"><b>Extensions</b></a> ·
  <a href="#security-model"><b>Security</b></a> ·
  <a href="#documentation"><b>Docs</b></a> ·
  <a href="#license"><b>License</b></a>
</p>

<img src="assets/banner.png" alt="VAST ETHER — Reverse Engineering &amp; Binary Analysis Framework" width="100%"/>

</div>

## Overview

**VAST ETHER** is a desktop studio for people who take binaries apart — malware analysts, vulnerability researchers, CTF players and students. It loads Windows PE and Linux ELF programs and libraries, disassembles and decompiles 32- and 64-bit x86 code, finds vulnerabilities and capabilities, detects and resolves obfuscation, compares versions, and observes samples **only inside a VM or container**. Every result says where it comes from and how certain it is, and everything you learn is saved in one verifiable `.vether` project.

It runs entirely on your machine: no account, no cloud, no telemetry. The installation holds the core studio; optional extensions — such as the **Kernel Research** workspace for Linux and Windows kernels and drivers — are chosen and installed from inside the app.

> [!IMPORTANT]
> **Analysed binaries are untrusted data — the host never executes them.** Static, symbolic and emulation engines interpret code. Dynamic analysis runs only through an isolation provider (Windows Sandbox, Hyper-V, any VM, Docker, Podman, bubblewrap, WSL2), after explicit consent for each run, with the network closed by default and verified from inside.

<table>
<tr>
<td align="center" width="20%"><b>Static analysis</b><br/><sub>loaders · disassembly · decompiler · CFG · xrefs · patching</sub></td>
<td align="center" width="20%"><b>Threat analysis</b><br/><sub>capabilities · ATT&CK / MBC · obfuscation · IOCs · unpacking</sub></td>
<td align="center" width="20%"><b>Vulnerability research</b><br/><sub>19 detectors · symbolic &amp; concolic · taint · triage · diffing</sub></td>
<td align="center" width="20%"><b>Isolated dynamic analysis</b><br/><sub>VMs &amp; containers · one-click backends · syscalls · behaviour</sub></td>
<td align="center" width="20%"><b>Kernel research</b><br/><sub>optional · attack surface · crashes · GDB / KD debugging · syzkaller</sub></td>
</tr>
</table>

## What's new in VAST ETHER 1.0

**VAST ETHER 1.0 is the first stable release** — free for non-commercial use. It brings together everything from the 1.0 betas and adds:

<table>
<tr>
<td width="50%" valign="top">

**32-bit programs** — PE32 executables, DLLs and drivers and ELF32 programs are analysed end to end: disassembly, graphs, IR, findings and **pseudocode with stack parameters and call arguments** (cdecl and stdcall, Windows APIs included). Stripped ELF programs get their `main`, i386 PIC stubs their import names.

**Windows programs in Windows Sandbox** — a fresh, disposable Windows with its own kernel for every run, nothing to set up: switch the Windows feature on with one click and run EXEs and DLLs isolated, without network and without access to your computer.

**Isolation that explains itself** — installing Windows Sandbox, Hyper-V, VirtualBox, VMware, WSL2 & co. says up front when **administrator rights** and a restart are needed, then shows the steps, the current phase, progress and the log; failures say why and what to do. A *This computer* check covers edition, Windows Sandbox, hardware virtualization, winget, WSL, disk and memory.

</td>
<td width="50%" valign="top">

**Visible loading** — every panel shows what it is waiting for (“Decompiling…”, “Building the control-flow graph…”, “Analysing … 45 %”), the status bar names running requests, graphs announce their layout.

**Themes as extensions** — VAST ETHER ships Obsidian and Light; every other theme is in *Get extensions*: **Crystal Clear** (a transparent window: your desktop shows through, blurred, behind frosted panels), **Anti-Matter** (a living void of dark matter and energy veins), **Bytes from Hell** (flowing lava, rising sparks and ash), **Gray Crow** (grey dusk, bare trees, a crow that opens its eyes, black feathers falling), **Rabbit Hole** (1.0.1: a slow fall down a shaft of fine green code, with streams of light running down the panel edges) and the classic and neon packs. One switch turns the animation off.

</td>
</tr>
</table>

### Also in 1.0

Kernel Research Extension, the *Get extensions* catalog with a lean installation, updates from inside the app, isolation backends with VM + sandbox combinations, Save Patched Binary, capability detection with ATT&CK/MBC, binary diffing and unpacking analysis — see the [changelog](CHANGELOG.md) and the release notes of [1.0.0](docs/releases/v1.0.0.md) and [1.0.1](docs/releases/v1.0.1.md) (new theme Rabbit Hole, calmer animated themes).

## Download

| File | For | |
|---|---|---|
| [**`VAST-ETHER_1.0.1_x64-setup.exe`**](https://github.com/dotbinKing/vast-ether/releases/download/v1.0.1/VAST-ETHER_1.0.1_x64-setup.exe) | Windows 10/11 x64 | **Installer** — per user, no administrator rights, Start menu, `.vether` file association, optional `vether` CLI on `PATH`, uninstaller |
| [`VAST-ETHER_1.0.1_x64-portable.zip`](https://github.com/dotbinKing/vast-ether/releases/download/v1.0.1/VAST-ETHER_1.0.1_x64-portable.zip) | Windows 10/11 x64 | **Portable** — unzip anywhere and run `VAST ETHER.exe` |
| [`SHA256SUMS`](https://github.com/dotbinKing/vast-ether/releases/download/v1.0.1/SHA256SUMS) · [`.sig`](https://github.com/dotbinKing/vast-ether/releases/download/v1.0.1/SHA256SUMS.sig) | — | Checksums of both files, signed with the VAST ETHER publisher key `47769a0b7b49abaf` |

All versions: [**Releases**](https://github.com/dotbinKing/vast-ether/releases). The build bundles the Z3 SMT solver, the in-guest analysis agent and the plugin SDK; plugins and optional modules are installed from inside the app. It needs the Microsoft Edge WebView2 Runtime, which Windows 10/11 already include. **Already installed?** Use the *Update* button in *Modules & Plugins* — projects, settings and extensions are kept.

> [!NOTE]
> The installer is not Authenticode-signed yet (the checksums and every extension are signed with the publisher key), so Windows SmartScreen may warn on first start: **More info → Run anyway**. Verify the download first:
> ```powershell
> Get-FileHash .\VAST-ETHER_1.0.1_x64-setup.exe -Algorithm SHA256
> ```
> and compare it with `SHA256SUMS`.

**System requirements:** Windows 10 (21H2+) or 11, x64 · 8 GB RAM (16 GB recommended for large binaries and symbolic execution) · 500 MB disk · for dynamic analysis: Hyper-V, a VM runner, Docker Desktop, Podman or WSL2.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Static analysis
- **PE32/PE32+ and ELF32/ELF64** loaders for programs, DLLs / shared objects and drivers, with an independent, bounded PE parser; imports resolved against libraries in the same project
- **Mach-O** and **raw shellcode** through installable format modules
- PE security metadata — Rich header, TLS, load config, CFG/SEH, resources, certificates, overlay — and **mitigations as declared / observed / effective**
- **x86 and x86-64 disassembly** with typed operands and register/flag effects; functions, basic blocks, **CFG, call graph, xrefs**, strings, constants
- **Decompiler** (F5) — structured pseudocode with recovered conditions, renameable variables and the instruction address of every statement
- **Plain-language explanations** of ~500 functions, instructions, concepts and techniques, on hover or with F1
- **Insights** — set a goal (find the flag, find the vulnerability, understand the malware) and get the next steps with evidence

### Threat analysis
- **Capabilities** — 84 rules describe what the code does (injection, persistence, crypto, C2, anti-analysis …) with **MITRE ATT&CK** and **MBC** mapping, matching functions and evidence; add your own rules in TOML
- **Obfuscation** — detects, explains, notifies and **resolves**: packers, virtualised code, control-flow flattening (original edges recovered, patches offered), encrypted strings (decoded by bounded emulation), API hashing (13 algorithms, names recovered), opaque predicates, anti-disassembly, MBA expressions (simplified), stack strings
- **IOC extractor** — URLs, domains, IPs, e-mail, Tor, registry keys, pipes, hashes, crypto wallets; exports CSV, JSON and **STIX 2.1**

### Patching
- Assemble from text, bytes, NOP, branch inversion, strings, integers, header flags, new sections — **by right-click** anywhere
- **Quick patches** for common goals (always / never take a branch, skip a call, return 0/1), each explained and previewed
- Live before/after preview, revert, **Save Patched Binary** (`name_patched.exe` next to the original, <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>S</kbd>) or *Save As…* — originals are never touched

</td>
<td width="50%" valign="top">

### Vulnerability research
- **19 detectors** with evidence and CWE: buffer overflows, OOB indices, off-by-one, use-after-free, double free, integer overflow in allocations, format strings, command injection, path traversal, TOCTOU, races, hard-coded secrets, weak crypto and randomness, DLL search-order hijacking …
- **Symbolic execution** (Z3, offline) with explained pruning — `unknown` and `timeout` are never treated as `unsat`
- **Concolic** input generation and **taint** analysis with sources, sinks and sanitizers; SSA, dominators, liveness, reaching definitions
- Sanitizer and crash **triage**, mitigation matrix, validation loop with minimised reproducers and fix verification
- **Binary Diff** — patch diffing by name, masked instruction hash, structure, call graph and similarity; changed functions aligned instruction by instruction

### Isolated dynamic analysis
- Providers: **Windows Sandbox (Windows programs, no setup), Hyper-V, QEMU, VirtualBox, VMware, Docker, Podman, bubblewrap, WSL2** — detected, switchable, installable with one click through official channels (nothing is bundled)
- **Combinations**: a Linux VM or WSL2 outside, a sandbox inside — two independent boundaries; the launcher ranks the options and picks the strongest
- **Consent per run**, bound to the exact plan; every host command is shown first
- Processes, modules, exceptions, API calls, **decoded system calls with call stacks**, coverage on the CFG, heap analysis, and a **behaviour report** with ATT&CK references
- **Unpacking** — finds code restored in memory at run time, carves unpacked PE/ELF images (mapped images converted back to file layout) and imports them for static analysis
- Immutable, digest-verified traces, replay and run comparison

### Projects, research and platform
- `.vether` projects: SQLite + content-addressed blobs + SHA-256 integrity, optional encryption
- **Knowledge graph** across binaries and projects with provenance for every edge
- **Reproducible experiments** with statistics, regression gates and remote workers
- Docking workspace with detachable windows, command palette, themes, accessibility (WCAG AA)
- **`vether` CLI** on the same typed core

</td>
</tr>
</table>

## Kernel research

The optional **VAST ETHER – Kernel Research Extension** adds a workspace for Linux and Windows kernels and drivers. Install it from *Modules & Plugins → Get extensions*; its Linux, Windows, GDB and KD modules come with it.

<table>
<tr>
<td width="50%" valign="top">

- **Interface Explorer** — socket protocols, packet handlers, netfilter hooks, file and device operations, ioctls, IRP dispatch routines and IOCTL codes, classified as *remote, guest, adjacent, local, physical, privileged*; **network-reachable pre-auth entry points first**, with a graph and reach counts
- **Crash Analyzer** — kernel logs, oopses, KASAN/KCSAN/KMSAN/UBSAN/lockdep, syzkaller reports, `!analyze -v` and dumps; grouped by signature, rated, marked *remote* when a network entry point is on the stack
- **Debugger** — GDB remote (QEMU gdbstub, KGDB) and KD/WinDbg: breakpoints and watchpoints by symbol, registers and stacks named with kernel symbols, stepping, path recording

</td>
<td width="50%" valign="top">

- **Test environments** — QEMU started by VAST ETHER with no network, a disposable disk and the debug stub on localhost; Hyper-V, VirtualBox and VMware with KDNET or serial debugging. Kernels run only in VMs
- **Instrumentation** — what a kernel was built with, configuration fragments with conflicts checked, container builds without network; Driver Verifier and ETW plans
- **Path Traveller** — recorded paths, ftrace, KCOV and ETW, stepped forward and back and followed in the CFG; **memory explorer** with BTF, DWARF and PDB types; **syzkaller**; reproducible **reports**
- Every frame, handler and trace event opens in disassembly, CFG or hex

</td>
</tr>
</table>

| Network-reachable attack surface of a Linux kernel | Kernel debugging over GDB |
|:---:|:---:|
| ![Interface Explorer](assets/screenshots/kernel-interfaces.png) | ![Kernel debugger](assets/screenshots/kernel-debugger.png) |
| **Crash grouped and marked as remotely reachable** | **Choosing extensions** |
| ![Crash Analyzer](assets/screenshots/kernel-crash.png) | ![Get extensions](assets/screenshots/extensions.png) |

## Screenshots

<div align="center">

<img src="assets/screenshots/capabilities.png" alt="Capabilities with ATT&amp;CK mapping" width="100%"/>
<sub><b>Capabilities</b> — what the code does, mapped to MITRE ATT&amp;CK, with the functions and evidence behind every match</sub>

</div>

<br/>

| Obfuscation detected and resolved | Binary Diff of a patched build |
|:---:|:---:|
| ![Obfuscation](assets/screenshots/obfuscation.png) | ![Binary Diff](assets/screenshots/diff.png) |
| **Decompiler with address comments** | **Symbolic Explorer** |
| ![Pseudocode](assets/screenshots/pseudocode.png) | ![Symbolic Explorer](assets/screenshots/explorer.png) |
| **Findings with evidence** | **Consent for an isolated run** |
| ![Finding](assets/screenshots/finding.png) | ![Consent](assets/screenshots/consent.png) |
| **Live event timeline of an isolated run** | **Runtime coverage on the CFG** |
| ![Timeline](assets/screenshots/timeline.png) | ![Coverage](assets/screenshots/coverage.png) |
| **Taint flow** | **Knowledge graph** |
| ![Taint](assets/screenshots/taint.png) | ![Knowledge graph](assets/screenshots/knowledge.png) |

## Quick start

1. **Install** — run the setup or unzip the portable build.
2. **Import** — <kbd>Ctrl</kbd>+<kbd>O</kbd> or drag files and folders into the window. Analysis starts automatically.
3. **Orient** — the **Overview** and **Where to start** rank the most interesting functions; **Capabilities** and **Obfuscation** tell you what you are dealing with.
4. **Navigate** — <kbd>G</kbd> go to address or name · <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> command palette · <kbd>F5</kbd> pseudocode · <kbd>N</kbd> rename · <kbd>X</kbd> xrefs · <kbd>F1</kbd> explain.
5. **Go deeper** — Findings, Symbolic Explorer, Taint, Binary Diff, or an isolated run from the **Session Launcher**.
6. **Extend** — *Modules & Plugins → Get extensions* for plugins, formats and the Kernel Research workspace.
7. **Save** — <kbd>Ctrl</kbd>+<kbd>S</kbd> writes a `.vether` project.

```powershell
vether pe       .\sample.exe                      # headers, sections, imports, mitigations
vether analyze  .\sample.exe --project case.vether
vether disasm   .\sample.exe --function main
vether cfg      .\sample.exe --function main --format dot
vether project verify case.vether                 # integrity check of every blob
```

## Extensions

VAST ETHER installs its core functions only. Everything else is chosen in **Modules & Plugins → Get extensions** (plug icon): *Refresh sources* reads what the native source [**dotbinKing/vast-ether-extensions**](https://github.com/dotbinKing/vast-ether-extensions) and your own sources offer, you tick what you need and install it with **one confirmation** that lists every package, permission and signer. New extensions start **switched off** — *Activate* turns them on together with the modules they need.

| Extension | Kind | What it does |
|---|---|---|
| Kernel Research Extension | plugin + 4 modules | Kernel Research workspace for Linux and Windows kernels and drivers |
| IOC extractor | plugin | Indicators of compromise → CSV, JSON, STIX 2.1 |
| Disassembler export | plugin | Your names and comments → IDA Pro, Ghidra, Binary Ninja, rizin, x64dbg |
| CTF helper | plugin | Flags in plain, Base64, hex, ROT13, XOR; rebuilds character checks |
| Entropy & API risk | plugins | Packed regions and risky API combinations |
| Mach-O, raw shellcode | modules | Additional formats |
| Crystal Clear | theme | Real glass: the window becomes transparent (Windows Acrylic) behind frosted panels |
| Anti-Matter · Bytes from Hell · Gray Crow | themes | Animated backgrounds: flowing dark matter, flowing lava with sparks and ash, a grey dusk with a crow |
| Classic themes · Neon theme pack | themes | Rage, Green Goblin · Neon Noir, Amber Terminal (only Obsidian and Light are built in) |

Plugins run **out of process** with time and memory limits and only the permissions you grant. Packages carry an **Ed25519 signature**: the badge shows *trusted key*, *signed by unknown key* or *unsigned*. Write your own in any language with the [Plugin SDK](docs/PLUGIN_SDK.md).

## Security model

- **Hostile input by default** — every parser is bounded by resource limits; malformed structures become diagnostics, never crashes.
- **No execution on the host** — interpretation for static and symbolic work, isolation providers for dynamic work, consent bound to the plan digest, network closed and verified from inside.
- **Tamper evidence** — hash-chained audit log, digest-verified traces, verifiable projects.
- **Kernels only in VMs** — QEMU without network, disposable disks, debug stubs on localhost; containers only for builds.
- **Signed extensions and updates** — Ed25519 signatures, SHA-256 checks, an update may not silently change its signer; application updates are checked against the signed `SHA256SUMS`.
- **Offline** — VAST ETHER goes online only to check for updates at start (switchable) and when you refresh extension sources; no telemetry, no account.

Found a vulnerability? Please report it privately: [SECURITY.md](SECURITY.md).

## Documentation

| | |
|---|---|
| **Using it** | [User manual](docs/USER_MANUAL.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Support matrix](docs/SUPPORT_MATRIX.md) |
| **Extending it** | [Plugin SDK](docs/PLUGIN_SDK.md) · [Extension sources](docs/EXTENSION_SOURCES.md) · [IPC commands](docs/API.md) · [Isolation runtime](docs/RUNTIME.md) |
| **Running it in an organisation** | [Administrator guide](docs/ADMIN_GUIDE.md) · [Threat model](docs/THREAT_MODEL.md) · [Experiments](docs/EXPERIMENTS.md) |
| **Project** | [Changelog](CHANGELOG.md) · [Roadmap](docs/ROADMAP.md) · [Security](SECURITY.md) · [Third-party licences](THIRD_PARTY_LICENSES.md) |

## Roadmap

| | Release | Scope |
|:---:|---|---|
| ✓ | **1.0 — Free** | First stable release: 32-bit PE/ELF, Windows programs in Windows Sandbox, isolation installs with admin/progress feedback and a computer check, visible loading everywhere, every theme besides Obsidian and Light as an extension (transparent Crystal Clear, animated Anti-Matter, Bytes from Hell, Gray Crow), plugin API 1.2 |
| ✓ | 1.0 beta 3 | Kernel Research Extension, *Get extensions* catalog with a lean installation, in-app updates, Save Patched Binary, plugin API 1.1 |
| ✓ | 1.0 beta 2 | Isolation backends: detection, one-click installation, VM + sandbox combinations, automatic choice |
| ✓ | 1.0 beta 1 | Capabilities with ATT&CK/MBC, Binary Diff, unpacking analysis, IOC and export plugins, package signing, public release |
| ✓ | 0.10 | Obfuscation detection and resolution |
| ✓ | 0.9 | One-click extensions from GitHub, Insights, heap analysis, Mach-O and shellcode modules, themes |
| ✓ | 0.1 – 0.8 | Foundation, Windows pipeline, isolated dynamic analysis, research engines, vulnerability research, knowledge base, experiments, plugin platform |
| ◦ | Pro | **VAST ETHER Pro** for teams and enterprises: licences per seat, regular official Pro plugins, project cloud, exploit finder |
| ◦ | 1.x | Authenticode-signed installer, hardware-verified Windows runs (Hyper-V, KD) |

## Feedback

- **Bugs and ideas:** [open an issue](https://github.com/dotbinKing/vast-ether/issues/new/choose).
- **Commercial use, licensing or partnership:** use the *Commercial licence* issue template.

## License

**Copyright © 2025–2026 Marlon Ciesielski. All rights not expressly granted are reserved.**

VAST ETHER is **source-unavailable software, free for noncommercial use** under the [PolyForm Noncommercial License 1.0.0](LICENSE). You may use it for personal research, study, teaching, hobby projects and in charitable, educational, public-research and government organisations.

**Commercial use** — including using it in a business, offering paid services built on it, or selling it or anything derived from it — **requires a separate commercial licence** from the author. Bundled third-party components keep their own licences ([THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)).

<div align="center">
<br/>
<img src="assets/logo.png" alt="" width="64"/>
<br/>
<sub><b>VAST ETHER</b> · created by <a href="https://github.com/dotbinKing">Marlon Ciesielski</a> · built in Rust and TypeScript · runs entirely on your machine</sub>
<br/><br/>
<sub><code>reverse-engineering</code> · <code>binary-analysis</code> · <code>malware-analysis</code> · <code>decompiler</code> · <code>disassembler</code> · <code>x86-64</code> · <code>pe</code> · <code>elf</code> · <code>symbolic-execution</code> · <code>vulnerability-research</code> · <code>deobfuscation</code> · <code>kernel</code> · <code>attack-surface</code> · <code>mitre-attack</code> · <code>sandbox</code> · <code>ctf</code></sub>
</div>
