# VAST ETHER user manual

VAST ETHER is an offline-first reverse-engineering and research workbench for Windows (primary) and Linux. It analyses x86-64 PE and ELF programs and libraries without running them. Dynamic analysis happens only inside isolated environments you choose. Everything stays on your computer unless you register a remote yourself.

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
   | Plugin SDK, reference plugins and samples | for writing and trying plugins |

3. The portable zip contains the same files and needs no installation.
4. Check downloads against `SHA256SUMS`.

After installing, *Settings → Self-test* checks the main workflows on your computer with temporary data.

On first start, the Overview shows a five-step **welcome guide**: import, explore, findings, experiments, share. *Got it* hides it for good.

## 2. Workspace

| Area | Contents |
|---|---|
| Top bar | menus, navigation history (Alt+←/→), breadcrumbs (binary › section › function › address), search (Ctrl+K) |
| Activity bar (left) | Project Explorer, Functions, Insights, Imports/Exports, Notes, Call Graph, isolated runs, traces, heap analysis, Symbolic Explorer, Findings, Knowledge, Experiments, Modules & Plugins, Search, Settings |
| Docking area | every view is a panel; drag tabs to dock, split, stack or reorder; double-click a tab to maximise |
| Status bar | core connection, active binary, cursor (VA, RVA, file offset, section, function), background jobs |

**Linked selection.** Selecting a function, address, finding, knowledge node or experiment updates every view showing it: disassembly, hex, pseudocode, graphs, properties, cross-references and findings. This also works across detached windows.

**Detached windows and monitors.**
- Click the arrow icon in a tab group's toolbar (next to *maximise*), or run *View → Move Current Panel to a New Window*. The panel then opens in its own window.
- Move that window to another monitor. It stays linked to the main window.
- *Return to main window* puts the panel back.
- Open windows come back at the same place after a restart.
- *View → Save Workspace Preset…* stores the layout plus every detached window with its position and monitor. Presets appear in the command palette.

**Themes.** *Settings → Appearance* offers:
- **Obsidian**: the default.
- **Light**.
- **Crystal Clear**: white and translucent, like rock crystal.
- **Rage**: red and orange on black.
- **Green Goblin**: emerald and translucent, with violet accents.
- Themes from visual plugins.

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

## 5. Dynamic analysis (isolated)

The **Session Launcher** runs a sample only in an isolated provider: Docker, Podman, bubblewrap, WSL2, Hyper-V or an external VM runner, after a consent dialog that states the isolation level.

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

*Modules & Plugins* (plug icon) has three tabs.

**Modules** are the core functions:
- They are grouped into binary formats, architectures, analysis and dynamic analysis.
- Each module has a switch.
- Built-in modules are always listed.
- Installable format modules add file formats. **Mach-O** and **raw code / shellcode** come with VAST ETHER.

**Plugins** add functions or looks:
- **IOC extractor**: URLs, domains, IPs, e-mail, Tor addresses, paths, named pipes, registry keys, hashes, Bitcoin/Ethereum/Monero wallets and user agents; common benign infrastructure is marked. Saves CSV, JSON and a STIX 2.1 bundle.
- **Disassembler export**: your functions, renames and comments as scripts for IDA Pro, Ghidra, Binary Ninja and rizin/radare2, and as an x64dbg database — rebased automatically.
- **CTF helper**: finds flags (plain, Base64, hex, ROT13, reversed, single-byte XOR) and rebuilds character checks and stack strings.
- **Neon theme pack**: two extra themes.
- **Entropy** and **API risk** plugins.

Built-in plugins are installed automatically and can be switched off but not removed.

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

## 11. Data and privacy

*Settings → Data & Privacy* shows:
- **Policy**: the defaults, or your organisation's managed policy and its source.
- **Network statement**: VAST ETHER connects to nothing unless you add a remote, check for updates, or grant a plugin network access. There is no telemetry.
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
