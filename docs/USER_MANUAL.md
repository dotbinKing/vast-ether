# VAST ETHER user manual

VAST ETHER is an offline-first reverse-engineering and research workbench for Windows. It analyses Windows PE (EXE, DLL, SYS) and Linux ELF programs and libraries, 32- and 64-bit x86, without running them. Dynamic analysis happens only inside isolated environments you choose. Everything stays on your computer unless you register a remote yourself.

## 1. Installing

1. Run `VAST-ETHER_<version>_x64-setup.exe`. It needs no administrator rights for a per-user installation.
2. Choose the components:

   | Component | Contains |
   |---|---|
   | Desktop application | required |
   | Command-line tool and experiment worker (`vether`) | recommended; experiments and plugins use it for isolation and memory limits |
   | Bundled Z3 solver | for the symbolic and concolic engines |
   | Agents | for isolated dynamic analysis in VMs and containers |
   | Benchmark datasets | the built-in experiment datasets |
   | Self-test and sample projects | the package the self-test installs, and sample `.vether` projects |

3. The portable zip contains the same files and needs no installation.
4. Check downloads against `SHA256SUMS`.

**Extensions.** VAST ETHER installs its core functions only, with the dark (*Obsidian*) and the light theme. Plugins, optional modules and every other theme (Crystal Clear, Anti-Matter, Bytes from Hell, Gray Crow, Rage, Green Goblin, Neon Noir, Amber Terminal) are chosen in *Modules & Plugins → Get extensions*: *Refresh sources* reads what the native source (`github.com/dotbinKing/vast-ether-extensions`) and your own sources offer — nothing is downloaded yet. Search or filter by kind and category, tick what you want and choose *Download & install*: one confirmation lists every package (including the modules a plugin needs), its permissions and who signed it. Installed extensions are **switched off** until you choose *Activate* (in the catalog, or with the switch under *Plugins* / *Modules*); activating a plugin also switches on the modules it needs. Tick *activate after installing* to skip that step.

**Updates.** When the computer is online, VAST ETHER looks for a new release at start (*Settings → Check for updates at start*). The update button (next to the extension sources in *Modules & Plugins*, and *Help → Check for VAST ETHER Updates…*) shows the current and the new version with the release notes, downloads the new setup, checks its SHA-256 against the release's `SHA256SUMS` and the publisher signature, and starts it. The setup installs over the current version: projects, settings, extensions and keys are kept. An update without signature is installed only after you confirm it.

After installing, *Settings → Self-test* checks the main workflows on your computer with temporary data.

On first start, the Overview shows a five-step **welcome guide**: import, explore, findings, experiments, share. *Got it* hides it for good.

## 2. Workspace

| Area | Contents |
|---|---|
| Top bar | menus, navigation history (Alt+←/→), breadcrumbs (binary › section › function › address), search (Ctrl+K) |
| Activity bar (left) | Project Explorer, Functions, Insights, Imports/Exports, Notes, Call Graph, isolated runs, traces, heap analysis, Symbolic Explorer, Findings, Knowledge, Experiments, Modules & Plugins, Search, Settings |
| Docking area | every view is a panel; drag tabs to dock, split, stack or reorder; double-click a tab to maximise |
| Status bar | core connection, active binary, cursor (VA, RVA, file offset, section, function), background jobs, and what is loading right now |

**Loading.** Whatever takes a moment says so: a panel that waits for the core shows a thin moving bar and a label at its top (“Decompiling…”, “Building the control-flow graph…”, “Searching…”, with the seconds after two), graphs show “Calculating the graph layout (n nodes, m edges)…”, and the status bar names the oldest running request (hover it for all of them).

**Linked selection.** Selecting a function, address, finding, knowledge node or experiment updates every view showing it: disassembly, hex, pseudocode, graphs, properties, cross-references and findings. This also works across detached windows.

**Detached windows and monitors.**
- Click the arrow icon in a tab group's toolbar (next to *maximise*), or run *View → Move Current Panel to a New Window*. The panel then opens in its own window.
- Move that window to another monitor. It stays linked to the main window.
- *Return to main window* puts the panel back.
- Open windows come back at the same place after a restart.
- *View → Save Workspace Preset…* stores the layout plus every detached window with its position and monitor. Presets appear in the command palette.

**Themes.** VAST ETHER ships two themes: **Obsidian** (dark, the default) and **Light**. Every other theme is a visual plugin in *Modules & Plugins → Get extensions*:
- **Crystal Clear theme**: real glass. The window becomes transparent (Windows Acrylic, Windows 10 1809 or later and Windows 11): your desktop and the windows behind show through, blurred, behind frosted panels.
- **Anti-Matter theme**: a living void — dark matter flows behind the panels, violet and cyan energy veins crawl through it, the flow bends around the mouse pointer, energy runs around every panel.
- **Bytes from Hell theme**: the same living flow, molten — lava runs through black crust in glowing channels and bends around the pointer, heat rises from below, small sparks and ash drift upwards.
- **Gray Crow theme**: grey dusk behind the panels — bare trees in the fog, a crow on a dead branch that now and then opens its eyes or leans forward, black feathers falling slowly.
- **Classic themes**: Rage (red and orange on black) and Green Goblin (emerald with violet accents).
- **Neon theme pack**: Neon Noir and Amber Terminal.

After *Activate*, choose the theme under *Settings → Appearance → Theme* (or type “theme” in the command palette). Animated backgrounds are drawn by VAST ETHER behind the panels (themes are data only and just choose them). Nothing follows the mouse pointer and nothing happens on clicks. *Settings → Appearance → Animated theme effects* switches them off; with *Reduce motion* they stand still; they pause while the window is hidden.

Changing the theme or appearance settings applies at once in every window, detached ones on other monitors included.

**Signals.** Things that need attention glow or pulse:
- Critical: pulses fast. Examples are calls to injection, execution or unsafe copy functions in the disassembly and imports, open critical findings, heap problems, and the strongest Insights candidates.
- Warning: pulses slowly. Examples are network, persistence and anti-analysis calls, and high findings.
- Running jobs: glow while they work.
- Modules and plugins: ready ones glow; failed ones pulse.

The theme sets the strength. *Reduce motion* keeps the glow and stops the pulsing.

**Hover explanations.** Rest the pointer on any of these for an explanation:
- an instruction, register, API or section;
- a function name: the explanation says what the function probably does and why, and which risky calls it makes;
- a call target.

API explanations also name their risk signal.

**Density, scale and motion.** In *Settings → Appearance*:
- **Density**: comfortable or compact.
- **Interface scale**: 85–150 %, on top of the Windows display scaling.
- **Reduce motion**: no animations. This also follows the OS setting.

Focus is always visible for keyboard use.

## 3. Projects

| Action | Where |
|---|---|
| New, open, save, save as | *File* menu, Ctrl+O / Ctrl+S / Ctrl+Shift+S |
| Import binaries | Ctrl+O, drag and drop files or folders (scanned recursively; duplicates detected by SHA-256) |
| Bundles, backups, reports | *File → Bundles, Backups & Reports* |

A `.vether` file holds:
- the inputs (optionally embedded), analysis results, notes, labels, bookmarks, comments and highlights
- patches, runs, research results and findings
- the workspace layout

It is a verified SQLite file: schema version, integrity check and content digest.

**Backups.** Before a project file is overwritten, the previous version is copied to the backup folder (10 per project; retention set by policy). Restore one from *Bundles & Reports → Backups*.

**Inspect before opening.** *Inspect a project file* shows the schema version, which migrations opening would apply, and whether the file is intact, without changing it.

**Bundles.**
- An export creates one `.vebundle` file with the project, a checksum and its provenance (tool version, source digest, what was included).
- You choose what goes in: binaries, findings, notes, research, runs, history, layout.
- *Remove file paths and your user name* replaces folders with file names and your home folder with `~`.
- *Encrypt with a passphrase* uses Argon2id and XChaCha20-Poly1305.
- Import checks the checksum (and passphrase), writes a normal project, verifies it and offers to open it. Binaries that were not included need *Relink*.

**Reports.**
- Formats: HTML (with navigation from findings to their evidence), Markdown or JSON.
- Contents: binaries with hashes, findings with evidence, notes, runs and reproducibility data (versions, input hashes, settings).
- For a PDF, open the HTML report and print it to PDF.

## 4. Static analysis

| View | What it shows |
|---|---|
| Overview | binaries, *Where to start* (ranked interesting functions, guided steps), research counts |
| Functions / Symbols | function list (provenance, reachability), imports, exports, symbols; filter and sort |
| Disassembly | linear listing with flow arrows, xref hints, comments, highlights (select a range, H to highlight) |
| Pseudocode | decompiled C-like code (F5), synchronised with the disassembly; rename variables |
| Control Flow / Call Graph | interactive graphs (mouse wheel or touchpad zoom, +/−/0, drag); *Whole binary* returns from a function to the full call graph |
| Hex | bytes with sections, highlights and patched-byte markers |
| PE Headers / Sections / Strings / Constants / IR | format details, mitigations (declared, observed, effective), entropy, strings, magic constants, the `ve.ir/1` intermediate representation |
| Properties, XRefs, Instruction | details for the cursor: function explanation (plain-language purpose with evidence), cross-references, typed operands |

**Patching.**
- Press Ctrl+E at the cursor, or right-click. Quick patches: always/never take a branch, skip a call, return 0 or 1. You can also assemble, fill or write strings.
- Patches are stored separately from the original input, and each can be enabled, disabled or reverted.
- *Export patched binary* writes a new file.

**Explanations.** Hover functions, instructions, registers and panel (?) icons, or press F1, for beginner explanations from the built-in knowledge base.

## 4a. Insights: set a goal

*Insights* (target icon) ranks what matters for the goal you choose:

| Goal | Looks for |
|---|---|
| Overview | notable features plus the functions to read first |
| CTF: find the flag / password check | input, comparisons (`strcmp`, `memcmp`), flag-like strings, success and failure messages, decoding loops |
| Network / command and control | sockets, HTTP, DNS, URLs, user agents |
| Cryptography / encoding | crypto APIs, algorithm constants, pure computation loops |
| Persistence | Run keys, services, scheduled tasks, self-copies |
| Anti-analysis | debugger and VM checks, timing |
| Process injection / code loading | remote threads, writing into other processes, executable memory |
| Input handling and memory safety | where outside input enters (network first) and reaches unsafe copies or commands |

How the ranking works:
- **Notable** lists facts such as writable+executable sections, high entropy (packed?), TLS callbacks, an entry point outside the code section, hidden imports, embedded executables, overlays, algorithm constants and URLs.
- Every function shows the evidence it was ranked on.
- The strongest candidates pulse.
- A click opens the function or address.

## 4b. Obfuscation: detect and resolve

*Obfuscation* (scan icon in the activity bar) checks every analysed binary for common obfuscation techniques. It is the built-in module `ve.analysis.obfuscation`, which you can switch off under *Modules & Plugins*.

- **Notification.** When an analysis finishes and the binary is obfuscated, a notification names the techniques. *Show* opens the panel.
- **Signals.** The activity-bar icon glows, and pulses for critical findings. Disassembly rows with a finding get a coloured dot; click it to open the panel.
- **Overview.** *Insights → Overview* also lists the obfuscation level once the check has run.

| Technique | How it is found | What is resolved |
|---|---|---|
| Packer / protector | section names (UPX, VMProtect, Themida, …), `UPX!` marker, near-random code, few imports | which packer, and the next step |
| Virtualised code | a loop that fetches a byte and dispatches through a table | the opcode fetch and dispatcher |
| Control-flow flattening | a state variable written with constants and compared in a dispatcher | the state → block table, the original edges, patches |
| String encryption | loops that transform bytes and write them back | the decoded strings |
| API hashing | constants that equal hashes of API names; PEB reads; hash loops | the API names |
| Opaque predicate | a branch that depends on input through a product, but never changes outcome | which way it always goes; a patch |
| Anti-disassembly | overlapping instructions, `jz`+`jnz` to one target, constant branches over junk bytes | the real path; patches |
| Hidden control transfer | `push X; ret`, `call $+5; pop` | the real target; a patch |
| Mixed boolean-arithmetic | dense mixes of logic and arithmetic | an equivalent simple expression, e.g. `eax = edi + esi` |
| Stack strings | text written onto the stack from constants | the text |
| Encoded data | Base64 / hex strings | a decoded preview (embedded executables are flagged) |
| Self-modifying code | stores into executable sections | the locations |

**Using the panel**
- Filter by technique (the chips) or by severity. Hover a technique to see its explanation.
- Each finding shows its confidence (*possible*, *likely*, *certain*), the function and address, the evidence and the resolution.
- *Add as comments* writes decoded strings, API names and simplified expressions into the disassembly as `deobf:` comments.
- *Apply patches* (on a finding) or *Patch all* removes the obfuscation in the working copy: opaque branches become unconditional, disguised jumps become direct, flattened blocks jump straight to their real successor. Patches are reversible in *Patches*. Re-analyse afterwards to see the cleaned-up code.

**How it works, and its limits**
- Nothing is executed natively.
  - String decoders are interpreted instruction by instruction in VAST ETHER's own IR evaluator, on the static data of the file, with a step limit. Library calls inside a decoder are modelled (allocation, copies, string length) or skipped.
  - Strings that are only built from run-time input stay hidden; an isolated run shows them.
- Opaque predicates and MBA are checked on randomized states. That is strong evidence, not a proof.
  - Linear comparisons (`== 3`, `<= 9`) are deliberately not reported, because random values rarely hit such narrow cases.
- Packed and virtualised code is identified, not unpacked. Use an isolated run, and for UPX the official `upx -d`.
- Large binaries are scanned within limits; the summary says when results are incomplete.

## 4c. Capabilities: what does the code do?

*Capabilities* (shield icon) describes behaviour in plain terms — "inject code via a remote thread", "persist via a Run registry key", "encrypt data with AES" — and maps it to **MITRE ATT&CK** and the **Malware Behavior Catalog (MBC)**. It is the built-in module `ve.analysis.capabilities`.

- 84 built-in rules cover anti-analysis, collection, communication, cryptography, process injection, file system, persistence (Windows and Linux), registry, discovery, privilege escalation, defense evasion, impact and run-time linking.
- Each capability lists the functions where it matched and the **evidence** (the APIs, strings, constants or code characteristics that satisfied the rule). Click a function to open it.
- The ATT&CK overview at the top groups everything by technique; hover a technique for its explanation.

**Your own rules.** Put TOML files into the `rules` folder of the VAST ETHER configuration directory. A rule with the same `id` replaces the built-in one.

```toml
[[rule]]
id = "custom/beacon"
name = "beacon to the C2 every minute"
namespace = "communication/c2"
attack = ["Command and Control::Application Layer Protocol [T1071]"]
match = "api:Sleep & (api:InternetOpenUrl | api:WinHttpSendRequest) & char:loop"
```

Terms: `api:`, `string:"…"`, `const:0x…`, `char:` (`nzxor`, `loop`, `tight-loop`, `peb`, `rdtsc`, `cpuid`, `int3`, `syscall`, `indirect-call`, `stack-string`) and, for `scope = "file"`, `import:`, `export:`, `section:`, `format:`. Operators: `!`, `&`, `|`, parentheses and `N of (a, b, c)`.

## 4d. Binary Diff

*Binary Diff* compares two binaries of the project: a vulnerable and a patched build, two versions of a malware family, a stripped and an unstripped copy. It is the built-in module `ve.analysis.diff`.

1. Choose binary A and B and press **Compare**.
2. The summary shows the overall similarity and how many functions are identical, changed, added or removed.
3. Functions are matched by name, by masked instruction hash (addresses and constants do not count), by structure, along the call graph and finally by similarity.
4. Click a changed function to see both versions side by side, aligned instruction by instruction: added lines green, removed lines red, lines whose operands changed amber.

**Saving a patched binary.** After patching, *File → Save Patched Binary* (Ctrl+Alt+S, or the button in *Patches*) writes `<name>_patched.<ext>` — e.g. `target_patched.exe` — next to the original. *Save Patched Binary As…* lets you choose the place. The original file is never changed.

## 5. Dynamic analysis (isolated)

The **Session Launcher** runs a sample only in an isolated provider, after a consent dialog that states the isolation level.

### Isolation backends

*Settings → Isolation…* or *Manage backends* in the launcher opens **Isolation Backends**. It has one card per technology:

| Family | Backends | Boundary |
|---|---|---|
| Virtual machines | Windows Sandbox, Hyper-V, QEMU, VirtualBox, VMware | separate kernel |
| Containers | Docker, Podman | namespaces and cgroups on the host kernel |
| Sandbox | bubblewrap | namespaces and a read-only system (Linux) |
| Subsystem | WSL2 | shared lightweight VM (Windows) |

**Windows programs (PE): Windows Sandbox.** On Windows 10/11 Pro, Enterprise and Education, **Windows Sandbox** runs Windows programs with nothing to set up: no image, no snapshot, no VM to configure. Switch it on once with *Switch on Windows Sandbox…* (the elevated `Enable-WindowsOptionalFeature … Containers-DisposableClientVM`, then restart Windows). Every run then starts a fresh, disposable Windows with its own kernel and throws it away afterwards. Inside, the program sees no network (unless the run allows it), no vGPU, no clipboard and nothing of this computer except the agent (mapped read-only) and one empty folder that carries the agent channel. Only one Windows Sandbox can be open at a time; close an open one before a run. The card *Your programs run in* at the top says which backend runs Windows and which runs Linux programs on this computer, and offers the next step when one is missing.

Each card shows whether the software was found (with its version), what it is good for, and a switch:
- **Switched off:** the backend is not checked and not offered anywhere.
- **Configure:** add VMs (name or `.vmx`/VM name, clean snapshot, guest OS, agent address) or a disposable QEMU guest (kernel and initramfs from `tooling/runtime/build-qemu-guest.sh`, or a disk image that starts in `-snapshot` mode). The Docker/Podman image and the WSL2 distribution are set here too. Edits are saved with *Save* in the footer; switches apply at once.
- **Install…:** missing software is installed on request through its official channel, never bundled with VAST ETHER and never from a third-party download. Before anything runs, the dialog says whether **administrator rights** are needed (Windows then shows its User Account Control prompt — choose *Yes*; VAST ETHER itself keeps running without admin rights), whether a **restart** is likely and roughly how much is downloaded, and lists every command (for example `winget install --id Oracle.VirtualBox`, `wsl.exe --install`, the elevated `Enable-WindowsOptionalFeature … Microsoft-Hyper-V`). After *Install* the same dialog shows the steps (prerequisites, download/installation, check), what happens now (“Downloading”, “Installing — confirm the Windows prompt…”), a progress bar where the installer reports progress, the elapsed time and the live log. *Continue in the background* keeps the progress on the card (click it to reopen the dialog); *Cancel installation* stops it. When it ends, the backend is detected again automatically; if Windows must restart first, the dialog and the card say so. A failed installation explains why and what to do (prompt declined, winget missing, Windows Home without Hyper-V or Windows Sandbox, virtualization switched off in the firmware, no network) and offers *Try again*.
- **This computer:** the card at the top checks what isolation needs: Windows edition, Windows Sandbox, hardware virtualization (firmware), administrator rights, the Windows Package Manager (winget), WSL, free disk space and memory, each with a fix when something is missing.
- **Re-check** detects all backends again; the button spins while it works, then a message says how many are ready and the time of the check is shown next to it.

**Combinations.** A Linux VM (QEMU, Hyper-V, VirtualBox, VMware) or WSL2 can hold a second boundary inside: bubblewrap, Docker or Podman runs inside the guest and starts the sample there. Escaping the inner sandbox still leaves the sample inside the VM. With WSL2 the inner sandbox also hides the Windows drives and the network. Combinations appear automatically for every Linux guest and every switched-on inner backend; the *Combinations* switch turns them all off. On Windows, the inner backends for WSL2 are installed inside the WSL distribution.

### Choosing the isolation for a run

The launcher's *Isolation* section starts on **Automatic**. It picks the strongest available option for the active binary's format and the policy's network setting, and shows why: the layers (for example *separate kernel (QEMU) inside namespaces + read-only system (bubblewrap)*), the reasons, and a strength meter. Ranking, strongest first:
1. a VM with a sandbox inside;
2. a VM alone (Windows Sandbox, disposable guests and snapshot reverts rank higher);
3. WSL2 with a sandbox inside, then a container;
4. bubblewrap alone, then WSL2 alone.

Local execution is never chosen automatically. Every option stays selectable. Unavailable ones show the reason (not installed, no VM configured, wrong guest OS for this format).

![Isolation backends](screenshots/m12-01-isolation.png)
![Automatic choice in the launcher](screenshots/m12-02-launcher.png)

**Heap analysis** (launcher option, module *Heap Analysis (dynamic)*) records every allocation and free, with return values: `malloc`/`calloc`/`realloc`/`free`, `RtlAllocateHeap`/`RtlFreeHeap`/`RtlReAllocateHeap`, and C++ `new`/`delete`. The *Heap* panel then shows:
- double frees and invalid frees;
- freed memory passed to later calls (use after free);
- copies past the end of a block (`memcpy`, `memset`, `strcpy` …, where observable);
- leaks;
- a live-memory timeline, the allocation sites, and the blocks.

Copies are checked when the program calls the function. On Linux, glibc's optimised `memcpy`/`strcpy` are watched at the program's PLT stubs. Accesses by plain instructions, inlined copies and `-fno-plt` calls are not observed. For those, use an ASan build or the research engines.

**Unpacking** (module *Unpacking Analysis (dynamic)*) finds code that a packed or encrypted program restores in memory. Switch on *Memory dumps at exit* in the launcher, run the program, then open the *Unpacking* panel:
- every captured region with its verdict — *unpacked program*, *unpacked code*, *generated code* or *data* — and a score;
- the evidence: executable memory that no file backs, changes to executable (`mprotect`, `VirtualProtect`, …), return addresses or thread starts inside the region, data passed to system calls, the share of decodable x86-64 code, entropy;
- whole programs (PE/ELF headers) inside the region. **Import PE/ELF** carves the program out — a PE image as loaded in memory is turned back into a file with its real load address — and analyses it like any other binary. **Import region as code** wraps plain code.

After importing, the *Obfuscation* and *Capabilities* panels show the unpacked code.

Traces, coverage, memory maps, processes, syscalls and behaviour appear in their panels and can be replayed and compared. The host never executes samples.

## 6. Research engines

Symbolic Explorer, Path Tree, Strategy Comparison, Taint Flow, SSA and Dataflow, Concolic, Solver Metrics and the State Inspector work on the IR. All have budgets and are deterministic for the same inputs.

## 7. Findings

*Findings → Scan* runs the detectors. They cover stack and heap overflows, format strings, command injection, use-after-free, integer issues, unchecked returns, weak randomness and crypto, permissions, temporary files, path traversal, DLL search path, off-by-one and termination.

Each finding has:
- class, CWE, severity and confidence
- evidence, hypotheses and the relevant mitigations
- a remediation

Validation campaigns re-run a test against a patched build. The CWE Explorer and the Mitigation Matrix give overviews.

## 8. Knowledge base

*Knowledge → Ingest project* adds binaries, functions, calls, runs, findings and their provenance to a graph shared across projects. Use it to search across projects, compare versions, ask why a relationship exists (Evidence Inspector), and follow the provenance timeline.

## 9. Experiments

Reproducible measurements on datasets: see [EXPERIMENTS.md](EXPERIMENTS.md).
1. Builder: dataset and template.
2. Run Queue.
3. Dashboard: statistics with confidence intervals and weak-claim flags.
4. Comparison and regression gates.
5. Reproducibility Inspector.

Experiments run on worker processes or on remotes you register (*Remotes*).

## 10. Modules, plugins and sources

*Modules & Plugins* (plug icon) has four tabs: *Plugins* and *Modules* (what is installed, each with a switch), *Get extensions* (what the sources offer) and *Sources*.

**Modules** are the core functions:
- They are grouped into binary formats, architectures, analysis and dynamic analysis.
- Each module has a switch.
- Built-in modules are always listed.
- Installable format modules add file formats, e.g. **Mach-O** and **raw code / shellcode** from the native source.

**Plugins** add functions or looks. None is installed with VAST ETHER; the native source offers among others:
- **IOC extractor**: URLs, domains, IPs, e-mail, Tor addresses, paths, named pipes, registry keys, hashes, Bitcoin/Ethereum/Monero wallets and user agents; common benign infrastructure is marked. Saves CSV, JSON and a STIX 2.1 bundle.
- **Disassembler export**: your functions, renames and comments as scripts for IDA Pro, Ghidra, Binary Ninja and rizin/radare2, and as an x64dbg database — rebased automatically.
- **CTF helper**: finds flags (plain, Base64, hex, ROT13, reversed, single-byte XOR) and rebuilds character checks and stack strings.
- **Themes**: Crystal Clear, Anti-Matter, Bytes from Hell, Gray Crow, the classic themes (Rage, Green Goblin) and the Neon theme pack (section 2, *Themes*).
- **Entropy** and **API risk** reference plugins.
- The **Kernel Research Extension** (section 10a).

Plugins that earlier versions installed automatically stay installed after an update and can now be removed.

**Sources** install modules and plugins with one click:
- The native source is the GitHub account **dotbinKing**.
- Add other GitHub accounts or an index (an `https://` address, or a local folder for offline use).
- *Refresh* reads the source. This is the only time VAST ETHER goes online for extensions.
- Available entries show their description (from the README) and an *Install* or *Update* button.
- Downloads are checked against the published SHA-256.

Publishing your own: see [EXTENSION_SOURCES.md](EXTENSION_SOURCES.md).

Plugin management:
- **Install** a `.vplugin`. The preview shows the publisher, signature and trust, permissions, limits and compatibility. Unsigned packages need a confirmation.
- **Run** a plugin on the selected function or the whole binary. Its comments can be saved into the project.
- **Enable or disable** a plugin; **update** it, or go **back** to the previous version.
- **Grant or revoke** network and file access.
- **Remove** it, with or without its data.
- **Trust** publisher keys.
- Files a plugin produces (scripts, CSV, STIX) appear under its result with **Copy** and **Save…**.

**Signatures and trust.** A signed package carries a seal: it proves who built it and that nobody changed it since. The badge in the plugin list says *trusted key* (signed by a publisher you trust — the official key is built in), *signed by unknown key* (seal intact, publisher not yet trusted: *Trust key* adds it) or *unsigned* (nobody vouches for it; installing needs a confirmation). Publishers sign with `vether plugin sign`; see `tooling/publisher/`.

A plugin that fails three times in a row is switched off automatically. To write plugins, see [PLUGIN_SDK.md](PLUGIN_SDK.md).

## 10a. Kernel Research (optional extension)

The **Kernel Research workspace** comes with the **VAST ETHER – Kernel Research Extension**. Choose it in *Modules & Plugins → Get extensions*; the install dialog lists the modules it needs (Linux kernels, Windows kernels, GDB debugging and, on Windows, KD debugging) with their permissions and signers, and installs them in one go. Then *Activate* it (the modules are switched on with it). Afterwards the workspace appears in the activity bar (circuit icon) and as *Open Kernel Research Workspace* in the command palette. Removing a module the extension needs is refused while the extension is installed.

**Overview.** Status of the extension, its modules and the tools on this computer (QEMU, Docker/Podman, kd.exe), counts of the research records, and the workflow.
- *Images & symbols*: import a bzImage (decompressed; symbols recovered from kallsyms), a vmlinux, a kernel module, a Windows driver or ntoskrnl.exe. Add symbols from System.map, `/proc/kallsyms`, a vmlinux with symbols or a PDB; they are named into the binary and the analysis runs again with them. Symbol folders are searched for matching PDBs and vmlinux files.
- *Environments*: test kernels in virtual machines only. A **QEMU** environment is started by VAST ETHER without network (unless you choose QEMU user networking), with a disposable disk and the GDB stub on 127.0.0.1; *stop at reset* lets you attach before the kernel boots. Snapshots are saved and loaded through QEMU's monitor. **Hyper-V, VirtualBox and VMware** VMs are reverted to their clean snapshot and debugged over KDNET or a serial pipe. The console is shown live; crash and sanitizer reports on it are added to *Crashes* automatically.
- *Instrumentation*: which of KASAN, KCSAN, KMSAN, UBSAN, lockdep, KCOV, KFENCE, kmemleak and KGDB a kernel was built with (from its embedded configuration, a `.config`, or its symbols), and a configuration fragment for the ones you choose, with conflicts (e.g. KASAN with KMSAN) checked. *Build in a container* builds the instrumented kernel from a source tree with Docker or Podman without network; every command is shown before it runs. For Windows: Driver Verifier, kernel debugging and ETW commands for the test VM.

**Interface Explorer.** The attack surface of a kernel image, module or driver: socket protocols, packet handlers, netfilter hooks, file and device operations, ioctls, sysfs/procfs, Windows IRP dispatch routines and IOCTL codes with the device's access rules. Each interface is classified by reachability — *remote*, *guest*, *adjacent*, *local*, *physical*, *privileged* — and authentication; **interfaces reachable from the network before authentication come first**, so likely remote attack paths are visible without going through everything else. Filter by reachability, switch to the graph (trust boundary → interface → handler), and open any handler in the control flow graph or disassembly. *Reaches* counts the functions a handler can call.

**Crash Analyzer.** Paste or import kernel logs, oopses, KASAN/KCSAN/KMSAN/UBSAN/lockdep reports, syzkaller reports, `!analyze -v` output or Windows kernel dumps. Reports are grouped by signature, rated (critical/high/medium/low) and marked *remote* when a network-reachable entry point is on the stack. Every frame opens in the disassembly, the CFG or the hex view of the matching binary.

**Debugger.** Attach to a running environment (GDB remote: QEMU gdbstub or KGDB) or to KD (`net:…`, `com:…`, `dump:<path>` on Windows). Registers and stack frames are named with the kernel's symbols. Breakpoints and watchpoints by symbol or address, continue, break, step, and *Record path*, which single-steps and stores the path for the Path Traveller.

**Trace & Path Traveller.** Recorded paths, ftrace (function, function_graph), KCOV/rawcover PCs and ETW traces (tracerpt CSV). Step forward and backward, over calls, or jump with the slider; the current event is followed in the CFG, disassembly, pseudocode or hex view. *Coverage on CFG* highlights every block the trace touched.

**Memory Explorer.** With a debug session: the guest's page mappings with their kernel regions, the loaded modules, and kernel objects decoded with their type layout from BTF, DWARF or PDB (e.g. `task_struct` at `init_task`). Pointers are followable.

**Fuzzing.** A syz-manager configuration from a QEMU environment, focused on network-reachable paths (TUN packet injection) or all syscalls; start and stop syz-manager (its web page stays on 127.0.0.1), and import its crashes with reproducers.

**Reports.** A Markdown or HTML report with the environments and their exact command lines, image hashes, instrumentation, the network-reachable attack surface, crash groups with stacks and reproducers, traces and debug sessions.

All results are research records saved with the project. Backends that are not available on this computer (for example KD on Linux) are marked as such.

## 11. Data and privacy

*Settings → Data & Privacy* shows:
- **Policy**: the defaults, or your organisation's managed policy and its source.
- **Network statement**: VAST ETHER connects to nothing unless you add a remote, check for updates (at start, switchable), refresh extension sources, or grant a plugin network access. There is no telemetry.
- **Crash reports**: opt-in, local only, no project data.
- **Stored data** by category, with sizes; *Export my data…* (tokens excluded) and per-category delete.
- **Audit log**: installs, grants, remotes, exports, imports, deletions. Its hash chain shows *chain intact*, or where it was changed.

## 12. Keyboard shortcuts

| Action | Keys |
|---|---|
| Command palette / go to anything | Ctrl+Shift+P / Ctrl+K |
| Import binary / open / save / save as | Ctrl+O / Ctrl+Shift+O / Ctrl+S / Ctrl+Shift+S |
| Go to address or name | G |
| Back / forward | Alt+← / Alt+→ |
| Disassembly ↔ graph | Space |
| Pseudocode | F5 |
| Explain | F1 |
| Rename function / project | N / F2 |
| Comment / note / bookmark | Shift+; / Ctrl+Shift+N / Ctrl+D |
| Patch at cursor | Ctrl+E |
| Cross-references | X |
| Highlight selection (hex, disassembly) | H (Shift+H removes) |
| Settings | Ctrl+, |

See also [TROUBLESHOOTING.md](TROUBLESHOOTING.md) and, for administrators, [ADMIN_GUIDE.md](ADMIN_GUIDE.md).
