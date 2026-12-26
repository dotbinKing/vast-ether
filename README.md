<div align="center">

<img src="assets/logo.png" alt="VAST ETHER logo" width="148"/>

# VAST ETHER

### Reverse engineering and binary analysis studio — offline, isolated, explainable

<p>
  <a href="https://github.com/dotbinKing/vast-ether/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dotbinKing/vast-ether?include_prereleases&style=for-the-badge&label=release&color=9D7BFF&labelColor=0B0912"/></a>
  <a href="https://github.com/dotbinKing/vast-ether/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/dotbinKing/vast-ether/total?style=for-the-badge&label=downloads&color=B69CFF&labelColor=0B0912"/></a>
  <img alt="Status: 1.5 stable, free" src="https://img.shields.io/badge/status-1.5%20stable%20%C2%B7%20free-3FB950?style=for-the-badge&labelColor=0B0912"/>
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
  <img alt="Tests" src="https://img.shields.io/badge/tests-412%20Rust%20%C2%B7%2036%20Vitest%20%C2%B7%2032%20E2E-2EA043?style=flat-square"/>
  <img alt="Offline" src="https://img.shields.io/badge/offline--first-no%20telemetry-9D7BFF?style=flat-square"/>
</p>

<p>
  <a href="https://github.com/dotbinKing/vast-ether/releases/download/v1.5.0/VAST-ETHER_1.5.0_x64-setup.exe"><img alt="Download the installer" src="https://img.shields.io/badge/Download-Setup.exe%20(Windows)-9D7BFF?style=for-the-badge&logo=windows&logoColor=white&labelColor=1B1530"/></a>
  &nbsp;
  <a href="https://github.com/dotbinKing/vast-ether/releases/download/v1.5.0/VAST-ETHER_1.5.0_x64-portable.zip"><img alt="Download the portable build" src="https://img.shields.io/badge/Download-Portable%20.zip-B69CFF?style=for-the-badge&logo=files&logoColor=white&labelColor=1B1530"/></a>
</p>

<p>
  <a href="#overview"><b>Overview</b></a> ·
  <a href="#download"><b>Download</b></a> ·
  <a href="#whats-new-in-vast-ether-15"><b>What's new</b></a> ·
  <a href="#features"><b>Features</b></a> ·
  <a href="#screenshots"><b>Screenshots</b></a> ·
  <a href="#quick-start"><b>Quick start</b></a> ·
  <a href="#extensions"><b>Extensions</b></a> ·
  <a href="#security-model"><b>Security</b></a> ·
  <a href="#documentation"><b>Docs</b></a> ·
  <a href="#license"><b>License</b></a>
</p>

<img src="assets/banner.png" alt="VAST ETHER — Reverse Engineering &amp; Binary Analysis Framework" width="100%"/>

</div>

## Overview

**VAST ETHER** is a desktop studio for people who take binaries apart — malware analysts, vulnerability researchers, CTF players and students. It loads Windows PE and Linux ELF programs and libraries, disassembles and decompiles 32- and 64-bit x86 code, finds vulnerabilities and capabilities, detects and resolves obfuscation, compares versions, and runs, debugs and tests programs **only in isolation: a virtual machine, a container or a sandbox**. Every result says where it comes from and how certain it is, and everything you learn is saved in one verifiable `.vether` project.

It runs entirely on your machine: no account, no cloud, no telemetry. The installation holds the whole studio, including **its own machines for Windows and Linux programs**; optional plugins and themes are chosen from inside the app.

> [!IMPORTANT]
> **Analysed binaries are untrusted data — VAST ETHER never runs them unprotected.** Static, symbolic and emulation engines interpret code. Dynamic analysis runs only through an isolation provider (VAST ETHER's own machines, its built-in sandbox, Windows Sandbox, Hyper-V, any VM, Docker, Podman, bubblewrap, WSL2), after explicit consent for each run, with the network closed by default and verified from inside. The built-in sandbox (Windows AppContainer) shares the Windows kernel with your computer; for malware use a machine.

<table>
<tr>
<td align="center" width="20%"><b>Static analysis</b><br/><sub>loaders · disassembly · decompiler · CFG · xrefs · patching</sub></td>
<td align="center" width="20%"><b>Threat analysis</b><br/><sub>capabilities · ATT&CK / MBC · obfuscation · IOCs · unpacking</sub></td>
<td align="center" width="20%"><b>Vulnerability research</b><br/><sub>values followed across functions · symbolic &amp; concolic · taint · triage · diffing</sub></td>
<td align="center" width="20%"><b>Isolated dynamic analysis</b><br/><sub>own Windows &amp; Linux machines · debugger · syscalls · behaviour</sub></td>
<td align="center" width="20%"><b>Testing</b><br/><sub>coverage-guided inputs · explained crashes · single functions with exact bounds</sub></td>
</tr>
</table>

## What's new in VAST ETHER 1.5

<img src="assets/screenshots/environments.png" alt="Environments for Windows programs and for Linux programs side by side: what is ready, what is missing, one button each" width="100%"/>

<table>
<tr>
<td width="50%" valign="top">

**A tenth of the false alarms, more weaknesses** — on 40 mature programs never looked at before the list shows 72 findings instead of 761; in the Juliet suite of NIST it shows 770 of 1504 mistakes instead of 665.

**404 rules for 341 ATT&CK techniques** — 252 for 198 before. On 282 ordinary programs only one is called likely to use a technique: a program made to load libraries into others.

**Packers and hidden texts** — all 300 packed programs of a fresh sample recognised (178 before), encrypted texts of the usual C++, Rust and Go libraries, names of stripped Go programs.

</td>
<td width="50%" valign="top">

**Windows and Linux, side by side** — every virtual machine, container and sandbox for both kinds of programs in one view, also before a file is open.

**Claude in view** — one click shows every call live; *Go along with Claude* moves your windows with it. Claude can show you places, read panels and press buttons; dialogs, settings and trust stay yours.

**Eight new extensions** — crypto finder, secrets finder, YARA rule maker, bill of materials, files inside files, C++ classes, Windows minidumps, damaged PE files. And **Amber**, light through old resin.

**Fixed** — the built-in sandbox (`CreateProcessW`, error 87).

</td>
</tr>
</table>

Details: [changelog](CHANGELOG.md), [release notes](docs/releases/v1.5.0.md).

<img src="assets/screenshots/claude.png" alt="The panel Claude: every call with time, kind and place" width="100%"/>

### From version 1.4

<img src="assets/screenshots/attack.png" alt="MITRE ATT&amp;CK matrix of a program: techniques seen in a run and techniques in its code" width="100%"/>

<table>
<tr>
<td width="50%" valign="top">

**Finds three times as many weaknesses** — 686 instead of 226 of 1504 test programs of NIST's Juliet suite, with fewer false reports on their repaired versions (49 instead of 61). New: division by zero, invalid release, leaks, dangling stack pointers, unsafe signal handlers, endless recursion and more.

**Sees through more obfuscation** — seven more techniques: anti-debugging, anti-VM, direct system calls, self-checks, junk code, embedded cryptography, unusual file layouts. Flattened code is recognised by its shape; never-changing conditions are proven. Ordinary programs are left in peace.

</td>
<td width="50%" valign="top">

**MITRE ATT&CK matrix** — version 20.2, 252 rules. Each technique says how well it is shown: seen in a run, likely, possible, or common in ordinary programs. One click leads to the function or the run; export for the ATT&CK Navigator.

**Heap analysis with one button** — nothing to switch on before. Ticks show what is there and what is missing.

**Gray Crow 1.2** — a foggy evening in bluish anthracite, and panels that let the crow through.

</td>
</tr>
</table>

Details: [release notes](docs/releases/v1.4.0.md).

### From version 1.3

<img src="assets/screenshots/workspace.png" alt="Functions on the left with their own search, the code of main in the middle" width="100%"/>

<table>
<tr>
<td width="50%" valign="top">

**Functions on the left** — with their own search: type `main`, press Enter. After an import the cursor is already there; `main` is recognised in Windows programs without symbols, too.

**Fits every window** — text, buttons and icons adapt to its size, panels rearrange, the bar on the left scrolls. Buttons have names instead of single letters.

**The debugger comes when it is needed** — and is put away again with one click. Every window can be moved, docked and detached.

</td>
<td width="50%" valign="top">

**Built-in sandbox** — runs and debugs Windows programs right away with Windows' own AppContainer: no download, no set-up, no administrator rights.

**Set up where it is needed** — the Session Launcher downloads the Windows or Linux machine itself. The Internet can be switched on for a run.

**Missing libraries** — looked for on the computer and taken along; what is still missing is named with what helps.

</td>
</tr>
</table>

Details: [release notes](docs/releases/v1.3.0.md).

### From version 1.2

<table>
<tr>
<td width="50%" valign="top">

**Its own machines** — one click sets up a Windows and a Linux machine from Microsoft's and Ubuntu's official files. No other software, no licence key, no administrator rights. Every run starts a fresh machine and leaves nothing behind. VirtualBox, the Windows Hypervisor Platform or KVM make it faster when they are there; without them the built-in emulation does the work.

**Input Testing** — VAST ETHER looks for inputs that make a program or a network server fail, from snapshots, led by the code they reach. Crashes are confirmed, shortened and explained down to the bytes that decide.

**Function Emulation** — run a single function with exact bounds around every buffer: what does this decoder answer, and is it safe for every input?

</td>
<td width="50%" valign="top">

**Analysis across functions** — values are followed from the network, files and arguments through the whole program. A finding shows the way step by step, which checks were passed, and whether it can be reached without logging in.

**Live debugger** (1.1) — breakpoints, stepping, hardware breakpoints, memory search and editing for Windows and Linux programs, in a CPU layout modelled on classic debuggers.

**Claude Code** — an MCP server and plugin come with VAST ETHER. Claude works in the open window, in the same project; installing, settings and deleting stay with you.

</td>
</tr>
</table>

**Kernel research is no longer part of VAST ETHER.** It is for applications on Windows and Linux: reverse engineering, analysis and vulnerability research. Projects and settings of earlier versions open as before. Details: [release notes](docs/releases/v1.2.0.md).

## Download

| File | For | |
|---|---|---|
| [**`VAST-ETHER_1.5.0_x64-setup.exe`**](https://github.com/dotbinKing/vast-ether/releases/download/v1.5.0/VAST-ETHER_1.5.0_x64-setup.exe) | Windows 10/11 x64 | **Installer** — per user, no administrator rights, Start menu, `.vether` file association, optional `vether` CLI on `PATH`, uninstaller |
| [`VAST-ETHER_1.5.0_x64-portable.zip`](https://github.com/dotbinKing/vast-ether/releases/download/v1.5.0/VAST-ETHER_1.5.0_x64-portable.zip) | Windows 10/11 x64 | **Portable** — unzip anywhere and run `VAST ETHER.exe` |
| [`SHA256SUMS`](https://github.com/dotbinKing/vast-ether/releases/download/v1.5.0/SHA256SUMS) · [`.sig`](https://github.com/dotbinKing/vast-ether/releases/download/v1.5.0/SHA256SUMS.sig) | — | Checksums of both files, signed with the VAST ETHER publisher key `47769a0b7b49abaf` |

All versions: [**Releases**](https://github.com/dotbinKing/vast-ether/releases). The build bundles the Z3 SMT solver, the program behind the machines (a changed QEMU, GPL 2, with its changes and licences) and the in-guest analysis agent; plugins and optional modules are installed from inside the app. It needs the Microsoft Edge WebView2 Runtime, which Windows 10/11 already include. **Already installed?** Use the *Update* button in *Modules & Plugins* — projects, settings and extensions are kept.

> [!NOTE]
> The installer is not Authenticode-signed yet (the checksums and every extension are signed with the publisher key), so Windows SmartScreen may warn on first start: **More info → Run anyway**. Verify the download first:
> ```powershell
> Get-FileHash .\VAST-ETHER_1.5.0_x64-setup.exe -Algorithm SHA256
> ```
> and compare it with `SHA256SUMS`.

**System requirements:** Windows 10 (21H2+) or 11, x64 · 8 GB RAM (16 GB recommended for large binaries and symbolic execution) · 500 MB disk, about 1 GB more for the machines, which are downloaded when you set them up.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Static analysis
- **PE32/PE32+ and ELF32/ELF64** loaders for programs, DLLs / shared objects and drivers, with an independent, bounded PE parser; imports resolved against libraries in the same project
- **Raw machine code** through an installable format module
- PE security metadata — Rich header, TLS, load config, CFG/SEH, resources, certificates, overlay — and **mitigations as declared / observed / effective**
- **x86 and x86-64 disassembly** with typed operands and register/flag effects; functions, basic blocks, **CFG, call graph, xrefs**, strings, constants
- **Decompiler** (F5) — structured pseudocode with recovered conditions, renameable variables and the instruction address of every statement
- **Plain-language explanations** of ~500 functions, instructions, concepts and techniques, on hover or with F1
- **Insights** — set a goal (find the flag, find the vulnerability, understand the malware) and get the next steps with evidence

### Threat analysis
- **Capabilities** — 404 rules for 341 techniques describe what the code does (injection, persistence, crypto, C2, anti-analysis …) with a **MITRE ATT&CK** matrix and **MBC** mapping, matching functions and evidence; add your own rules in TOML
- **Obfuscation** — detects, explains, notifies and **resolves**: packers, virtualised code, control-flow flattening (original edges recovered, patches offered), encrypted strings (decoded by bounded emulation), API hashing (13 algorithms, names recovered), opaque predicates, anti-disassembly, MBA expressions (simplified), stack strings, anti-debugging, anti-VM, direct system calls, self-checks, junk code, embedded ciphers
- **IOC extractor** — URLs, domains, IPs, e-mail, Tor, registry keys, pipes, hashes, crypto wallets; exports CSV, JSON and **STIX 2.1**

### Patching
- Assemble from text, bytes, NOP, branch inversion, strings, integers, header flags, new sections — **by right-click** anywhere
- **Quick patches** for common goals (always / never take a branch, skip a call, return 0/1), each explained and previewed
- Live before/after preview, revert, **Save Patched Binary** (`name_patched.exe` next to the original, <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>S</kbd>) or *Save As…* — originals are never touched

</td>
<td width="50%" valign="top">

### Vulnerability research
- **Values followed across functions**, from outside to the mistake, with every check on the way
- **Function Emulation** with exact bounds around every buffer
- **19 detectors** with evidence and CWE: buffer overflows, OOB indices, off-by-one, use-after-free, double free, integer overflow in allocations, format strings, command injection, path traversal, TOCTOU, races, hard-coded secrets, weak crypto and randomness, DLL search-order hijacking …
- **Symbolic execution** (Z3, offline) with explained pruning — `unknown` and `timeout` are never treated as `unsat`
- **Concolic** input generation and **taint** analysis with sources, sinks and sanitizers; SSA, dominators, liveness, reaching definitions
- Sanitizer and crash **triage**, mitigation matrix, validation loop with minimised reproducers and fix verification
- **Binary Diff** — patch diffing by name, masked instruction hash, structure, call graph and similarity; changed functions aligned instruction by instruction

### Isolated dynamic analysis
- **Own machines for Windows and Linux programs**, set up with one click
- **Built-in sandbox** for Windows programs, without any set-up
- **Debugger** for Windows and Linux programs, 32- and 64-bit
- **Input Testing** with snapshots and coverage, for files, standard input, arguments and network servers
- Other providers: **Windows Sandbox (Windows programs), Hyper-V, QEMU, VirtualBox, VMware, Docker, Podman, bubblewrap, WSL2** — detected, switchable, installable with one click through official channels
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
- **`vether` CLI** on the same typed core, and an **MCP server for Claude Code** (`vether mcp`)

</td>
</tr>
</table>

## Screenshots

<div align="center">

<img src="assets/screenshots/capabilities.png" alt="Capabilities with ATT&amp;CK mapping" width="100%"/>
<sub><b>Capabilities</b> — what the code does, mapped to MITRE ATT&amp;CK, with the functions and evidence behind every match</sub>

</div>

<br/>

| Obfuscation detected and resolved | Binary Diff of a patched build |
|:---:|:---:|
| ![Obfuscation](assets/screenshots/obfuscation.png) | ![Binary Diff](assets/screenshots/diff.png) |
| **Heap analysis: released twice** | **Gray Crow theme** |
| ![Heap analysis](assets/screenshots/heap.png) | ![Gray Crow](assets/screenshots/gray-crow.jpg) |
| **Decompiler with address comments** | **Symbolic Explorer** |
| ![Pseudocode](assets/screenshots/pseudocode.png) | ![Symbolic Explorer](assets/screenshots/explorer.png) |
| **Findings with evidence** | **Consent for an isolated run** |
| ![Finding](assets/screenshots/finding.png) | ![Consent](assets/screenshots/consent.png) |
| **Live event timeline of an isolated run** | **Runtime coverage on the CFG** |
| ![Timeline](assets/screenshots/timeline.png) | ![Coverage](assets/screenshots/coverage.png) |
| **Taint flow** | **Knowledge graph** |
| ![Taint](assets/screenshots/taint.png) | ![Knowledge graph](assets/screenshots/knowledge.png) |

| **Input Testing: crashes of a server, found and explained** | **A single function, tested with exact bounds** |
| ![Input Testing](assets/screenshots/testing.png) | ![Function Emulation](assets/screenshots/emulation.png) |

## Quick start

1. **Install** — run the setup or unzip the portable build.
2. **Import** — <kbd>Ctrl</kbd>+<kbd>O</kbd> or drag files and folders into the window. Analysis starts automatically.
3. **Orient** — the **Overview** and **Where to start** rank the most interesting functions; **Capabilities** and **Obfuscation** tell you what you are dealing with.
4. **Navigate** — <kbd>G</kbd> go to address or name · <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> command palette · <kbd>F5</kbd> pseudocode · <kbd>N</kbd> rename · <kbd>X</kbd> xrefs · <kbd>F1</kbd> explain.
5. **Go deeper** — Findings, Symbolic Explorer, Taint, Binary Diff, Input Testing, or an isolated run from the **Session Launcher**. Set up the machines once under **Isolation Backends**.
6. **Extend** — *Modules & Plugins → Get extensions* for plugins, formats and themes.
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
| IOC extractor | plugin | Indicators of compromise → CSV, JSON, STIX 2.1 |
| Disassembler export | plugin | Your names and comments → IDA Pro, Ghidra, Binary Ninja, rizin, x64dbg |
| CTF helper | plugin | Flags in plain, Base64, hex, ROT13, XOR; rebuilds character checks |
| Raw machine code | module | Code without a program around it |
| Crystal Clear | theme | Real glass: the window becomes transparent (Windows Acrylic) behind frosted panels |
| Anti-Matter · Bytes from Hell · Gray Crow | themes | Animated backgrounds: flowing dark matter, flowing lava with sparks and ash, a grey dusk with a crow |
| Classic themes · Neon theme pack | themes | Rage, Green Goblin · Neon Noir, Amber Terminal (only Obsidian and Light are built in) |

Plugins run **out of process** with time and memory limits and only the permissions you grant. Packages carry an **Ed25519 signature**: the badge shows *trusted key*, *signed by unknown key* or *unsigned*. Write your own in any language with the [Plugin SDK](docs/PLUGIN_SDK.md).

## Security model

- **Hostile input by default** — every parser is bounded by resource limits; malformed structures become diagnostics, never crashes.
- **No unprotected execution** — interpretation for static and symbolic work, isolation providers for dynamic work, consent bound to the plan digest, network closed and verified from inside.
- **Tamper evidence** — hash-chained audit log, digest-verified traces, verifiable projects.
- **Machines without a network** — VAST ETHER's own machines have no network card and see nothing of this computer.
- **Claude Code only if you allow it** — on this computer only, with a key that changes with every start; no installation, no settings, no deletion of projects.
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
| ✓ | **1.5 — Fewer false alarms, both systems, Claude in view** | A tenth of the false alarms, 341 ATT&CK techniques, environments for Windows and Linux programs in one view, a panel for what Claude does, eight new extensions |
| ✓ | **1.4 — Findings, obfuscation, ATT&CK** | Deeper search for weaknesses, seven more obfuscation techniques, ATT&CK matrix from code and runs, heap analysis with one button |
| ✓ | **1.3 — Layout, sandbox** | Functions on the left with their own search, every window size, built-in sandbox, set-up in the launcher |
| ✓ | **1.2 — Machines, tests, Claude** | Own Windows and Linux machines, Input Testing, Function Emulation, analysis across functions, MCP server for Claude Code; kernel research left the project |
| ✓ | 1.1 | Live debugger for Windows and Linux programs, CPU layout |
| ✓ | **1.0 — Free** | First stable release: 32-bit PE/ELF, Windows programs in Windows Sandbox, isolation installs with admin/progress feedback and a computer check, visible loading everywhere, every theme besides Obsidian and Light as an extension (transparent Crystal Clear, animated Anti-Matter, Bytes from Hell, Gray Crow), plugin API 1.2 |
| ✓ | 1.0 beta 3 | *Get extensions* catalog with a lean installation, in-app updates, Save Patched Binary, plugin API 1.1 |
| ✓ | 1.0 beta 2 | Isolation backends: detection, one-click installation, VM + sandbox combinations, automatic choice |
| ✓ | 1.0 beta 1 | Capabilities with ATT&CK/MBC, Binary Diff, unpacking analysis, IOC and export plugins, package signing, public release |
| ✓ | 0.10 | Obfuscation detection and resolution |
| ✓ | 0.9 | One-click extensions from GitHub, Insights, heap analysis, format modules, themes |
| ✓ | 0.1 – 0.8 | Foundation, Windows pipeline, isolated dynamic analysis, research engines, vulnerability research, knowledge base, experiments, plugin platform |
| ◦ | Pro | **VAST ETHER Pro** for teams and enterprises: licences per seat, regular official Pro plugins, project cloud, exploit finder |
| ◦ | 1.x | Authenticode-signed installer, hardware-verified Windows runs |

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
<sub><code>reverse-engineering</code> · <code>binary-analysis</code> · <code>malware-analysis</code> · <code>decompiler</code> · <code>disassembler</code> · <code>x86-64</code> · <code>pe</code> · <code>elf</code> · <code>symbolic-execution</code> · <code>vulnerability-research</code> · <code>deobfuscation</code> · <code>fuzzing</code> · <code>debugger</code> · <code>mitre-attack</code> · <code>sandbox</code> · <code>ctf</code></sub>
</div>
