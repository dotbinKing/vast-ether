<div align="center">

<img src="assets/logo.png" alt="VAST ETHER logo" width="148"/>

# VAST ETHER

### Reverse engineering and binary analysis studio — offline, isolated, explainable

<p>
  <a href="https://github.com/dotbinKing/vast-ether/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/dotbinKing/vast-ether?include_prereleases&style=for-the-badge&label=release&color=9D7BFF&labelColor=0B0912"/></a>
  <a href="https://github.com/dotbinKing/vast-ether/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/dotbinKing/vast-ether/total?style=for-the-badge&label=downloads&color=B69CFF&labelColor=0B0912"/></a>
  <img alt="Status: public beta" src="https://img.shields.io/badge/status-public%20beta-E2A93B?style=for-the-badge&labelColor=0B0912"/>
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
  <img alt="Tests" src="https://img.shields.io/badge/tests-312%20Rust%20%C2%B7%2026%20Vitest%20%C2%B7%2021%20E2E-2EA043?style=flat-square"/>
  <img alt="Offline" src="https://img.shields.io/badge/offline--first-no%20telemetry-9D7BFF?style=flat-square"/>
</p>

<p>
  <a href="https://github.com/dotbinKing/vast-ether/releases/download/v1.0.0-beta.1/VAST-ETHER_1.0.0-beta.1_x64-setup.exe"><img alt="Download the installer" src="https://img.shields.io/badge/Download-Setup.exe%20(Windows)-9D7BFF?style=for-the-badge&logo=windows&logoColor=white&labelColor=1B1530"/></a>
  &nbsp;
  <a href="https://github.com/dotbinKing/vast-ether/releases/download/v1.0.0-beta.1/VAST-ETHER_1.0.0-beta.1_x64-portable.zip"><img alt="Download the portable build" src="https://img.shields.io/badge/Download-Portable%20.zip-B69CFF?style=for-the-badge&logo=files&logoColor=white&labelColor=1B1530"/></a>
</p>

<p>
  <a href="#overview"><b>Overview</b></a> ·
  <a href="#download"><b>Download</b></a> ·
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

**VAST ETHER** is a desktop studio for people who take binaries apart — malware analysts, vulnerability researchers, CTF players and students. It loads Windows PE and Linux ELF programs and libraries, disassembles and decompiles x86-64 code, finds vulnerabilities and capabilities, detects and resolves obfuscation, compares versions, and observes samples **only inside a VM or container**. Every result says where it comes from and how certain it is, and everything you learn is saved in one verifiable `.vether` project.

It runs entirely on your machine: no account, no cloud, no telemetry.

> [!IMPORTANT]
> **Analysed binaries are untrusted data — the host never executes them.** Static, symbolic and emulation engines interpret code. Dynamic analysis runs only through an isolation provider (Hyper-V, any VM, Docker, Podman, bubblewrap, WSL2), after explicit consent for each run, with the network closed by default and verified from inside.

<table>
<tr>
<td align="center" width="25%"><b>Static analysis</b><br/><sub>loaders · disassembly · decompiler · CFG · xrefs · patching</sub></td>
<td align="center" width="25%"><b>Threat analysis</b><br/><sub>capabilities · ATT&CK / MBC · obfuscation · IOCs · unpacking</sub></td>
<td align="center" width="25%"><b>Vulnerability research</b><br/><sub>19 detectors · symbolic &amp; concolic · taint · triage · diffing</sub></td>
<td align="center" width="25%"><b>Isolated dynamic analysis</b><br/><sub>VMs &amp; containers · syscalls · behaviour · memory dumps</sub></td>
</tr>
</table>

## Download

| File | For | |
|---|---|---|
| [**`VAST-ETHER_1.0.0-beta.1_x64-setup.exe`**](https://github.com/dotbinKing/vast-ether/releases/download/v1.0.0-beta.1/VAST-ETHER_1.0.0-beta.1_x64-setup.exe) | Windows 10/11 x64 | **Installer** — per user, no administrator rights, Start menu, `.vether` file association, optional `vether` CLI on `PATH`, uninstaller |
| [`VAST-ETHER_1.0.0-beta.1_x64-portable.zip`](https://github.com/dotbinKing/vast-ether/releases/download/v1.0.0-beta.1/VAST-ETHER_1.0.0-beta.1_x64-portable.zip) | Windows 10/11 x64 | **Portable** — unzip anywhere and run `VAST ETHER.exe` |
| [`SHA256SUMS`](https://github.com/dotbinKing/vast-ether/releases/download/v1.0.0-beta.1/SHA256SUMS) | — | Checksums of both files |

All versions: [**Releases**](https://github.com/dotbinKing/vast-ether/releases). The build bundles the Z3 SMT solver, the in-guest analysis agent, the official plugins and the format modules. It needs the Microsoft Edge WebView2 Runtime, which Windows 10/11 already include.

> [!NOTE]
> The beta is not yet code-signed, so Windows SmartScreen may warn on first start: **More info → Run anyway**. Verify the download first:
> ```powershell
> Get-FileHash .\VAST-ETHER_1.0.0-beta.1_x64-setup.exe -Algorithm SHA256
> ```
> and compare it with `SHA256SUMS`.

**System requirements:** Windows 10 (21H2+) or 11, x64 · 8 GB RAM (16 GB recommended for large binaries and symbolic execution) · 500 MB disk · for dynamic analysis: Hyper-V, a VM runner, Docker Desktop, Podman or WSL2.

## Features

<table>
<tr>
<td width="50%" valign="top">

### Static analysis
- **PE64 and ELF64** loaders for programs, DLLs / shared objects and drivers, with an independent, bounded PE parser; imports resolved against libraries in the same project
- **Mach-O** and **raw shellcode** through installable format modules
- PE security metadata — Rich header, TLS, load config, CFG/SEH, resources, certificates, overlay — and **mitigations as declared / observed / effective**
- **x86-64 disassembly** with typed operands and register/flag effects; functions, basic blocks, **CFG, call graph, xrefs**, strings, constants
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
- Live before/after preview, revert, **export to a new file** — originals are never touched

</td>
<td width="50%" valign="top">

### Vulnerability research
- **19 detectors** with evidence and CWE: buffer overflows, OOB indices, off-by-one, use-after-free, double free, integer overflow in allocations, format strings, command injection, path traversal, TOCTOU, races, hard-coded secrets, weak crypto and randomness, DLL search-order hijacking …
- **Symbolic execution** (Z3, offline) with explained pruning — `unknown` and `timeout` are never treated as `unsat`
- **Concolic** input generation and **taint** analysis with sources, sinks and sanitizers; SSA, dominators, liveness, reaching definitions
- Sanitizer and crash **triage**, mitigation matrix, validation loop with minimised reproducers and fix verification
- **Binary Diff** — patch diffing by name, masked instruction hash, structure, call graph and similarity; changed functions aligned instruction by instruction

### Isolated dynamic analysis
- Providers: **Hyper-V**, any VM via runner config (QEMU, VirtualBox, VMware …), **Docker, Podman, bubblewrap, WSL2**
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
6. **Save** — <kbd>Ctrl</kbd>+<kbd>S</kbd> writes a `.vether` project.

```powershell
vether pe       .\sample.exe                      # headers, sections, imports, mitigations
vether analyze  .\sample.exe --project case.vether
vether disasm   .\sample.exe --function main
vether cfg      .\sample.exe --function main --format dot
vether project verify case.vether                 # integrity check of every blob
```

## Extensions

Modules and plugins install with one click from **Modules & Plugins → Sources** (plug icon). The official source is [**dotbinKing/vast-ether-extensions**](https://github.com/dotbinKing/vast-ether-extensions); you can add your own GitHub sources.

| Extension | Kind | What it does |
|---|---|---|
| IOC extractor | plugin | Indicators of compromise → CSV, JSON, STIX 2.1 |
| Disassembler export | plugin | Your names and comments → IDA Pro, Ghidra, Binary Ninja, rizin, x64dbg |
| CTF helper | plugin | Flags in plain, Base64, hex, ROT13, XOR; rebuilds character checks |
| Entropy & API risk | plugins | Packed regions and risky API combinations |
| Mach-O, raw shellcode | modules | Additional formats |
| Themes | visual | Obsidian, Light, Crystal Clear, Rage, Green Goblin, Neon |

Plugins run **out of process** with time and memory limits and only the permissions you grant. Packages carry an **Ed25519 signature**: the badge shows *trusted key*, *signed by unknown key* or *unsigned*. Write your own in any language with the [Plugin SDK](docs/PLUGIN_SDK.md).

## Security model

- **Hostile input by default** — every parser is bounded by resource limits; malformed structures become diagnostics, never crashes.
- **No execution on the host** — interpretation for static and symbolic work, isolation providers for dynamic work, consent bound to the plan digest, network closed and verified from inside.
- **Tamper evidence** — hash-chained audit log, digest-verified traces, verifiable projects.
- **Offline** — nothing is fetched unless you add an extension source; no telemetry, no account.

Found a vulnerability? Please report it privately: [SECURITY.md](SECURITY.md).

## Documentation

| | |
|---|---|
| **Using it** | [User manual](docs/USER_MANUAL.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Support matrix](docs/SUPPORT_MATRIX.md) |
| **Extending it** | [Plugin SDK](docs/PLUGIN_SDK.md) · [Extension sources](docs/EXTENSION_SOURCES.md) · [IPC commands](docs/API.md) |
| **Running it in an organisation** | [Administrator guide](docs/ADMIN_GUIDE.md) · [Threat model](docs/THREAT_MODEL.md) · [Experiments](docs/EXPERIMENTS.md) |
| **Project** | [Changelog](CHANGELOG.md) · [Roadmap](docs/ROADMAP.md) · [Security](SECURITY.md) · [Third-party licences](THIRD_PARTY_LICENSES.md) |

## Roadmap

| | Release | Scope |
|:---:|---|---|
| ✓ | **1.0 beta** | Capabilities with ATT&CK/MBC, Binary Diff, unpacking analysis, IOC and export plugins, package signing, public release |
| ✓ | 0.10 | Obfuscation detection and resolution |
| ✓ | 0.9 | One-click extensions from GitHub, Insights, heap analysis, Mach-O and shellcode modules, themes |
| ✓ | 0.1 – 0.8 | Foundation, Windows pipeline, isolated dynamic analysis, research engines, vulnerability research, knowledge base, experiments, plugin platform |
| ◦ | 1.0 | Code-signed installer, hardware-verified Windows runs, stabilisation from beta feedback |
| ◦ | Studio | Team workspaces, result exchange and marketplace for results and premium plugins |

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
<sub><code>reverse-engineering</code> · <code>binary-analysis</code> · <code>malware-analysis</code> · <code>decompiler</code> · <code>disassembler</code> · <code>x86-64</code> · <code>pe</code> · <code>elf</code> · <code>symbolic-execution</code> · <code>vulnerability-research</code> · <code>deobfuscation</code> · <code>mitre-attack</code> · <code>sandbox</code> · <code>ctf</code></sub>
</div>
