# Changelog

## 1.5.2 — 2026-12-26

### Fixed — looking for environments
- **No more Windows message boxes about missing files.** *SDL2.dll*, *SDL2_image.dll*, *brlapi-0.8.dll*, *libcacard-0.dll* and the like belonged to a separately installed, incomplete QEMU that VAST ETHER started to ask for its version. An installation that lacks files is not started any more; its card names the program and the files. Whatever else VAST ETHER starts reports a missing library to VAST ETHER instead of opening a window.
- If there are several installations of QEMU, a complete one is taken.
- Docker Desktop's own WSL distribution is not offered as an environment any more, also when an earlier version had chosen it. Combinations whose outer part is not there are not listed one by one.

VAST ETHER's own Windows and Linux machines never needed that QEMU; they bring their own.

## 1.5.1 — 2026-12-26

### Fixed — themes from extensions
- **An updated theme appears at once.** After *Update all*, an update, a rollback, switching off or removing, VAST ETHER kept drawing the themes it had read at the start; the new Amber only came after a restart. The active theme is now drawn anew, in every window. If its package is switched off, the base theme takes over and the choice is kept.
- An update of an active extension no longer says that it is switched off.

### Changed — catalog
- *Get extensions* lists the themes in a package by name, and the search finds them: "Amber" was hidden in the "Neon theme pack". The package is called *Amber and Neon Noir (themes)* now.

## 1.5.0 — 2026-12-26

### Added — Windows and Linux programs, on every system
- **Every environment in one view.** The Session Launcher (also before a file is open) and *Isolation Backends* list all virtual machines, containers and sandboxes twice: for Windows programs and for Linux programs. What is ready, what is missing and why, and the button that sets it up.

### Fixed — built-in sandbox
- **`CreateProcessW: Win32 error 87` is gone.** Inside the sandbox Windows does not let a program open the device `NUL`, which was used as empty input; an empty file takes its place. Before the sandbox is offered, a small program now runs through it completely (start, output, end), and the self-test checks it.

### Changed — finding weaknesses
- **More found, about ten times fewer false alarms.** Measured at the confidence the list shows:

| | 1.4.0 | 1.5.0 |
|---|---|---|
| Juliet suite of NIST, 1504 tests, found | 665 | 770 |
| the same with hints | 721 | 878 |
| findings on 20 mature programs (used while tuning) | 428 | 43 |
| findings on 40 other programs, never looked at before | 761 | 72 |

- New kinds: steps in the wrong order (sockets, cryptography), locks taken twice, text functions on buffers that were never written, overlapping copies, sizes in characters handed over as bytes, secrets left in reallocated memory and on the stack.
- A program that never checks whether it got memory gets one finding with all its places instead of one for each. What rests on the form of the code alone is a hint now.
- `a && f(a)` is followed as what it is; this was the most frequent cause of false alarms.

### Changed — obfuscation
- **Packers:** all 300 packed programs of a fresh sample of a public collection are recognised, 178 before; of 323 ordinary programs in it 3 were flagged, and none after the corrections made since.
- Encrypted texts without loops (obfstr, xorstr, litcrypt, Obfuscate, garble), renamed symbols (garble, .NET obfuscators), Heaven's Gate, programs that move other code into memory, calculated and relative states of flattened code.
- Function names of stripped Go programs are read from Go's own table.
- Of 300 system programs never looked at before one was flagged (corrected since), of 152 programs from PyPI and npm none.

### Changed — MITRE ATT&CK
- **404 rules for 341 techniques**, 252 for 198 before. Small numbers that decide what a call means (which hook, which kind of socket) are read now; a dozen older rules could never match without them.
- On 282 ordinary programs only one is said to be *likely* to use a technique, and it is a program for loading a library into others. The usual start code of Visual C++ is no debugger check any more.

### Added — Claude Code
- **One click shows what Claude does.** *Claude* in the status bar and in the bar on the left opens a panel with every call live: question, steps, answer, time, place. *Go along with Claude* moves your code windows with it, *Lock Claude out* ends its access at once.
- **Claude can use the window.** The new tool `window` shows you a place or panel, reads any panel, runs commands of the palette, presses buttons, fills fields and leaves you a message. Dialogs, settings, plugins, isolation, policy and publishing stay yours: Claude reads them, you press.

### Added — extensions (not part of the installer)
- Plugins: **Crypto finder**, **Secrets finder**, **YARA rule maker**, **Bill of materials** (CycloneDX), **Files inside files**, **C++ classes**.
- Modules: **Windows minidump** (dumps of a process) and **Damaged or dumped PE** (erased headers, images from memory).

### Changed — window
- The logo and name inside the window are gone; the window frame has them.
- **Amber** is a theme of its own now instead of one colour for everything: light through old resin with bubbles in it, ivory text, and teal, green, rose and blue that set registers, texts, numbers and comments apart. Part of the *Neon theme pack* 1.1.0.

## 1.4.0 — 2026-12-25

### Added — finding weaknesses
- **The deep search finds about three times as many mistakes.** On 1504 test programs of the public Juliet suite of NIST it finds 686 instead of 226, and reports 49 instead of 61 mistakes in the repaired versions of the same programs.
- New kinds: division by zero, releasing memory that was not allocated, files and memory that are never released, pointers to a stack frame that is gone, unsafe signal handlers, recursion without an end, settings controlled from outside, writes in front of a block, command text from outside, uninitialised values across functions.
- Conditions of several parts, loops and switches in debug builds, wide characters, functions with any number of arguments and libraries linked into the program are followed.
- The same mistake is reported once with all its places. Long or guessed ways lower the confidence.

### Added — obfuscation
- **Seven more techniques:** anti-debugging, anti-VM, direct system calls, self-checks of code, junk code, embedded cryptography (AES, RC4, TEA, own Base64 alphabets and more) and unusual file layouts with carriers such as PyInstaller and NSIS.
- Flattened control flow is recognised by its shape, also with jump tables and calculated states. Conditions that never change are proven where the arithmetic allows it.
- On VAST ETHER's own set of examples (12 builds with three compilers) 330 of 348 cases are found, 123 before. Of 152 ordinary programs none is called obfuscated any more, 30 before.

### Added — MITRE ATT&CK
- **A matrix of the techniques of a program**, ATT&CK version 20.2, each with how well it is shown: seen in a run, likely, possible, or common in ordinary programs. A click shows what it rests on and leads to the function or the run. Can be saved as a layer for the ATT&CK Navigator.
- **252 rules instead of 84**, for 198 techniques. They use decoded texts and functions behind hashes from the obfuscation analysis, and look across the functions a function calls.
- Recorded runs count: what a run has shown stands in the matrix as seen.
- On 142 ordinary programs 13 notable techniques are left, 198 before.

### Changed — heap analysis
- **One button.** *Heap Analysis* starts the run itself with everything it needs and shows the result. Nothing has to be switched on before. Where it is not possible, it says why. Ticks show what is there and what is missing, and every normal run records the heap by itself. Debugging sessions do not, because it would slow down stepping; they say so.

### Changed — Gray Crow
- Panels let the crow through, in a bluish anthracite of a foggy evening, with drifting mist.

### Changed — Claude Code
- `overview` with `part: attack` gives the ATT&CK matrix with the evidence. The overview separates what a program does from what every program does.

### Fixed
- *Call Stack crashed* (React error #185).
- Small number variables in unoptimised programs were read too wide by the decompiler.
- Jump tables behind loops were not followed, so parts of a function were missing.

## 1.3.0 — 2026-12-25

### Added — running programs at once
- **Built-in sandbox for Windows programs.** Runs, records and debugs a program right away: no download, no set-up, no administrator rights. It uses Windows' own AppContainer: the program cannot reach the user's files, other programs or the network, and everything of it is deleted after the run. VAST ETHER starts a trial program first and offers the sandbox only where that really works. It shares the Windows kernel with the computer; for malware the Windows machine is the stronger place, and is taken when it is there.
- **What is missing is set up where it is needed.** The Session Launcher downloads and sets up the Windows or Linux machine itself, with progress, instead of sending the user elsewhere.
- **Network for each run:** off, or the Internet over the normal connection.
- **Missing libraries:** looked for in the program's folder, in Windows, in Visual Studio (also debug versions), the Windows SDK, MinGW, MSYS2, Git and the search path, and taken along. What is still missing is named with what helps. A program that never started says which library was missing instead of just ending.
- `main` is recognised in Windows programs without symbols (MinGW, Visual C++, 32- and 64-bit). Command `analysis.start_point`.

### Changed — workspace
- **The functions are back on the left**, with their own search (Ctrl+F): type `main`, press Enter. A click shows the function in the code window that is open. After an import the cursor is on `main`.
- **The debugger opens when it is needed.** Starting a debug session opens CPU, Registers, Stack and Dump; *Close debugger* puts away what opened by itself. All windows can be moved, docked and detached as before; *View → Debugger Layout* has the dense arrangement of 1.1 and 1.2.
- **Everything fits the window.** Text, buttons and icons adapt to its size (*Settings → Appearance → Fit the size to the window*), panels rearrange their contents, the window opens no larger than the screen and can be made as small as 720 × 460.
- The single letters in the tool bar are now buttons with names; what does not fit is under *More*. The bar on the left can show names, too; when the window is low, it scrolls with the mouse wheel or the arrows at its ends.
- The search at the top finds tools, windows and commands.
- Running without any isolation is not offered any more. Only the isolation policy can switch it on.

### Changed — Claude Code
- `run` and `debug_start`: `where: sandbox` and `internet: yes`, both only when the user asks for it. `run_result` names missing libraries. `functions` says where the program's own code begins.

### Fixed
- The contents of the window could become wider and higher than the window, so that buttons at the edge were out of reach.
- A debug session whose machine or program did not start waited for ever; it says why now.
- *Isolation Backends* named VirtualBox as ready for programs when the virtual machine it was given does not exist.
- A virtual machine that does not exist is reported in plain words.
- Commands typed quickly one after the other in the debugger are carried out in that order, and names are known right after the start.

## 1.2.0 — 2026-12-25

### Added — own machines
- **VAST ETHER brings its own machines for Windows and Linux programs.** *Isolation Backends* sets each up with one click from Microsoft's and Ubuntu's official files: no other software, no licence key, no administrator rights. They run through KVM, the Windows Hypervisor Platform, VirtualBox or VAST ETHER's own processor emulation, whichever is there; the card says which and why. A run starts a fresh machine and leaves nothing behind.
- Libraries a program needs are taken along from its folder and from this computer; the plan names them and says what is missing.
- Installed virtualization software is found where it really is (registry, usual folders), and each backend says what exactly keeps it from being used.

### Added — testing
- **Input Testing:** looks for inputs that make a program or a network server fail. It starts every try from a snapshot just before the input is read, keeps inputs that reach new code, solves comparisons, and repairs lengths and checksums. Crashes are confirmed, shortened and explained: kind of mistake, instruction, deciding bytes, way through the program. They become findings.
- **Follow the input:** what a program does with one input, every comparison with the bytes it depends on.
- **Function Emulation:** a single function (32- and 64-bit, Windows and Linux) interpreted with exact bounds around every buffer: what it answers for an input, or what goes wrong with other ones.

### Added — analysis
- **Values are followed through the whole program**, across calls: where they come from, which checks they pass, whether the access fits. A finding shows the way of the data step by step and whether it can be reached without logging in. What turns out to fit is rated down.
- `analysis.routes`, `analysis.tree`, `analysis.code_search`, `analysis.fields`, `analysis.emulate`, `vuln.origin`, `vuln.finding.add`.
- **Large programs:** the vulnerability scan keeps the time it is given, uses all processors and goes on where it stopped when it is asked again. Functions with thousands of blocks or unrolled hash rounds no longer take minutes or run out of memory.
- **Far fewer false reports.** Function beginnings come from the exception tables of ELF files as well; jump tables end where the function ends; functions with any number of arguments, filling and copying in one instruction (`rep stos`, `rep movs`) and loops that read until everything is there are understood. Lifetime, uninitialised-value and format rules check that a way through the function really exists before they report it.
- Symbolic execution goes through jump tables and tables of values.
- Pseudocode for more vector code; calls that never return end a block; Windows functions of 32-bit programs clean up the stack correctly more often.

### Added — Claude Code
- **MCP server and plugin** (`vether mcp`, 56 tools). *Settings → Claude Code* connects it. Claude works in the open window, in the same project; its calls are listed under *Analysis Jobs*. Installing, trusting plugins, settings and deleting projects stay with the user; programs run only in isolation.

### Removed
- **Kernel research** left VAST ETHER: the workspace, its commands (`kernel.*`), the extension and its modules. VAST ETHER is for applications on Windows and Linux. Settings and projects of earlier versions open as before.
- The Mach-O module and the two example plugins are no longer offered; the examples stay in the source under `plugins/examples/`.

### Changed
- The extension source has folders for plugins, modules and themes; `vether plugin index` reads them.
- The installer always includes the agents and the machine program, and replaces `vether.exe` even while Claude Code uses it.

### Fixed
- Windows programs had no working network, COM or registry-based services inside the agent because the system folder was not passed on.
- "Checks for a debugger" was reported for harmless uses of `NtQueryInformationProcess`.
- Two mistakes from the same source in one function were merged into one finding.
- The address of a stack variable that is handed from one block to another was missing in the pseudocode.
- On x64 Windows, the parts of a function described separately in the exception table were taken for functions of their own.

## 1.1.0 — December 2026

### Added — debugger
- **Live debugger for ELF and PE programs.** A program started in isolation can be stopped at its entry point, run to breakpoints, single-stepped (into, over, to return, to cursor), paused and restarted. All threads stop together. Linux uses ptrace; Windows uses the debug API, including 32-bit programs under WoW64. Command `runtime.debug`; state changes arrive as the event `runtime.debug`.
- **CPU layout as the default workspace:** a CPU view in debugger style (address, bytes, instruction, comment; uppercase notation, `<&import>` names, string and pointer comments), Registers (flags, segments, x87, XMM, MXCSR, debug registers, LastError/LastStatus, editable), an argument pane, the Stack with return addresses, Dump 1–5, Breakpoints, Threads, Call Stack, Modules and Locals with live values; a debugger toolbar, a command line (`bp`, `g`, `t`, `p`, `rtr`, `d`, `u`, `r`, …) and the debug state in the status bar. The listing uses a compact monospace font (Lucida Console / Consolas); themes are unchanged.
- **Static breakpoints:** set before the program runs (F2 or the gutter), kept per binary and armed when the module loads.
- Session Launcher: a *Debugger* option for every provider; debug sessions may last up to 24 hours.
- **Hardware breakpoints** (DR0–DR3): execute, write and access, 1–8 bytes, for every thread including new ones; from the CPU and dump context menus, a stack slot, or `bph`/`bphc`. Linux and Windows (also 32-bit programs).
- **Run to user code** (Alt+F9): temporary breakpoints on every function of the program and on the return addresses on the stack, so callbacks from libraries (e.g. `main` from the C runtime) stop too.
- **Expressions** in Ctrl+G, the dump address and the command line: hex, registers, module and function names, `+ - *`, `[pointer]`; live preview while typing. New commands `eval`, `bph`, `bphc`; `r REG=EXPR`.
- **Branch arrows** in the CPU side bar (live and static), with “Jump is taken / not taken” for the current instruction.
- Dumps: select bytes, hardware breakpoints and pointer following from the context menu, expressions as address.
- Faster stepping: one request per step — the core waits for the stop and answers with registers, stack, breakpoints, threads and (only when needed) code. `runtime.debug` `snapshot`, `wait_ms`, `run_until`, `stop_id`.
- Exception stops say what was accessed (“writing 10”, SIGSEGV “at 10”).
- **Conditional and logging breakpoints** with hit counters and tracepoints (log only), evaluated in the agent: registers, `$hits`, `$tid`, memory reads, C operators; log texts with `{expr}`, `{d:…}`, `{s:…}`, `{u:…}`. Dialog, Breakpoints view, `bpcond`/`bplog`/`bptrace`.
- **Find in memory** (Ctrl+B): text, UTF-16 or hex with `??` wildcards, in all readable memory or one region; `runtime.debug` `find_memory`, `memory_regions`.
- **Memory Map** follows regions into the dump and searches them during a debug session.
- **Editing the running program:** Edit bytes (Ctrl+E), Fill with NOPs, Set new origin here (Ctrl+*). Ctrl+E outside a paused session still patches the file.
- **Watch** view: expressions evaluated at every stop, kept per binary.

### Changed
- **Renaming the project** moved from F2 to **Shift+F2**; F2 now toggles a breakpoint.
- Layout version 12: saved layouts from earlier versions are replaced by the CPU layout once.
- Lists in background tabs (e.g. Disassembly) now jump to the cursor when they are shown.
- Function keys (F2–F12) work while a text field has focus, e.g. F9 from the debugger's command line.

### Fixed
- The trap flag the debugger sets internally is no longer shown in the flags (Windows).
- The debugger's stop message and the CPU info line show function, section and file offset again (`analysis.resolve` was called with the wrong field).
- The toolbar's “Run to user code” ran to the analysis cursor.
- Register values above 2^53 were rounded when edited (now passed as hex).
- Data addresses after the last function of a module no longer show as “function+offset” (functions end at their size).

## 1.0.1 — 2026-12-13

### Added — themes
- **New background `matrix`** (theme token `effect.ambient`): a slow, calm fall down an endless shaft of fine green code — dense columns of small glyphs, streams of code running into the depth, specks of data flying past, soft rings of light travelling down the shaft. Used by the new **Rabbit Hole** theme (extension, needs 1.0.1).
- **New panel effect `rain`** (theme token `effect.border`): thin streams of light fall down the panel edges at different speeds; the side bar carries the same rain and a slow scan line runs along the title and status bars. *Reduce motion* stops it.

### Changed
- **Theme backgrounds no longer react to the mouse.** The Anti-Matter and Bytes from Hell backgrounds move on their own; nothing bends around the pointer any more (only the Gray Crow's eyes still follow it).

## 1.0.0 — 2026-12-13

**VAST ETHER 1.0 (Free)** — the first stable release. Everything from the
1.0 betas, plus:

### Added — 32-bit programs (PE32, ELF32)
- **32-bit x86 is analysed end to end:** PE32 executables, DLLs and drivers and ELF32 programs and shared objects (PIE and non-PIE) are loaded, disassembled, lifted (`ve.lift.x86/1`), drawn as graphs, decompiled, scanned for vulnerabilities and capabilities, compared and patched. Until now they were rejected.
- **Pseudocode for 32-bit code:** stack parameters become named parameters (`classify(int a1)`), calls get the arguments pushed or stored for them (`CreateFileA(file_name, 0x80000000, 0, 0, 3, 0, 0)`), stdcall callees that remove their arguments (`ret n`, Windows APIs) keep the stack in step, frame realignment (`and esp, -16`) is understood, and variables are shown relative to `esp`.
- **PE32 metadata:** optional header, TLS (callbacks are function seeds), load configuration (SafeSEH table, CFG), delay imports; SafeSEH is evaluated for 32-bit images and high-entropy ASLR is marked not applicable.
- **ELF improvements for 32- and 64-bit:** PLT stubs of position-independent i386 code (`jmp [ebx+off]`) are named after their import, `__x86.get_pc_thunk.*` helpers are recognised, lazy-binding `.plt` stubs next to `.plt.sec` (IBT) are no longer reported as hundreds of nameless functions, and `main` of stripped programs is found from the C runtime's start code (named with the source *heuristic*).
- ARM, AArch64 and MIPS ELF files load with a clear note that they cannot be disassembled yet.

### Changed — isolation on Windows
- **Installing virtualization software says what it needs and shows what happens.** The dialog states up front whether administrator rights are needed (Windows' User Account Control prompt), whether a restart is likely and the approximate download size. After *Install* it shows the steps (prerequisites, installation, check), the current phase (“Downloading”, “Installing — confirm the Windows prompt…”), a progress bar when the installer reports progress, the elapsed time and the live log. *Continue in the background* keeps the progress on the backend's card; *Cancel installation* stops it.
- **Results are explained:** success with “restart Windows to finish” when needed; failures say why and what to do (administrator prompt declined, winget missing, Windows Home without Hyper-V, virtualization switched off in the firmware, download failed) with *Try again*. The backend is detected again automatically when an installation ends.
- **This computer:** a new card checks the Windows edition, hardware virtualization, administrator rights, the Windows Package Manager, WSL, free disk space and memory, each with the fix when something is missing (`runtime.host.check`).
- **Re-check gives feedback:** the button spins while checking, a message reports how many backends are ready, and the time of the last check is shown. The same for *Re-check providers* in the Session Launcher.
- Enabling Hyper-V now captures the elevated command's output and reports a declined prompt.

### Added — Windows programs in Windows Sandbox
- **New isolation backend: Windows Sandbox** (Windows 10/11 Pro, Enterprise, Education). Windows programs (PE) run in a clean, disposable Windows with its own kernel: no image, no snapshot, no VM to set up. *Switch on Windows Sandbox…* enables the Windows feature (administrator, restart); after that every run starts a fresh sandbox and throws it away afterwards.
- Inside, the program sees no network (unless the run allows it), no vGPU, no clipboard, printer, audio or video input, and nothing of this computer except the agent (mapped read-only) and one empty folder that carries the agent channel (a file pipe — no network needed). The guest shuts itself down when the run ends; teardown closes a sandbox that is still open and verifies that none is left.
- The Session Launcher recommends Windows Sandbox for Windows programs when it is available. A new card *Your programs run in* names the backend for Windows and for Linux programs on this computer and offers the next step when one is missing; *This computer* checks whether Windows Sandbox is switched on.
- Agent transport `--file-pipe DIR` (shared folder) next to stdio, serial, TCP, Unix and Hyper-V sockets.

### Added — visible loading everywhere
- Every panel that waits for the core shows a moving bar and a label at its top (“Decompiling…”, “Building the control-flow graph…”, “Searching…”, with the seconds after two).
- **Panels that need the analysis say so while it runs:** the disassembly, functions list, control-flow graph, call graph, pseudocode, IR, constants, capabilities and obfuscation panels show “Analysing <binary>…” with the current stage, a progress bar and the time instead of an empty area — or *Analyse now* when nothing runs.
- Graphs, the knowledge graph, the path tree, pseudocode, IR, capabilities and the obfuscation check show what they are computing in the middle of the panel while they load (and a small note over the old graph while it is replaced).
- The status bar names the oldest running request (hover for all of them).
- Graphs show “Calculating the graph layout (n nodes, m edges)…” while they are laid out.

### Changed — appearance
- **Only the dark (Obsidian) and the light theme ship with VAST ETHER.** Crystal Clear, Rage and Green Goblin moved into extensions like every other theme: *Crystal Clear theme*, *Classic themes* (Rage, Green Goblin), *Neon theme pack*, *Anti-Matter theme*, *Bytes from Hell theme* and *Gray Crow theme* in *Get extensions*. A chosen theme that is no longer installed falls back to Obsidian until it is installed again. The plugin SDK is no longer installed either (it is on GitHub).
- **Crystal Clear is real glass:** the window becomes transparent (Windows Acrylic, Windows 10 1809+ and Windows 11). The desktop and the windows behind show through, blurred, behind frosted, translucent panels. Without native window material the panels are frosted over a soft light (no more geometric facets).
- **Animated themes** draw only a living background behind the panels. **Anti-Matter**: dark matter flows, violet and cyan energy veins crawl through it, the flow bends around the mouse pointer, energy runs around every panel. **Bytes from Hell**: the same living flow, molten — lava runs through black crust in glowing channels and bends around the pointer, heat rises from below, small sparks and ash drift upwards. **Gray Crow**: grey dusk with bare trees in the fog, a crow on a dead branch that now and then opens its eyes (they follow the pointer) or leans forward, distant flocks, black feathers falling slowly. Activating a theme plugin offers to use its theme at once.
- **No pointer or click effects:** no light around the mouse pointer, no waves, bursts or sparks on clicks or keyboard navigation, no brighter border on the focused panel — in every theme.
- *Settings → Appearance → Animated theme effects* switches the animation off; with *Reduce motion* it stands still; it pauses while the window is hidden.
- **Fixed:** a maximised tab group stayed maximised after a restart and hid the Explorer, Properties and bottom panels, so after importing a binary no function list was visible. A maximised group is now undone at start and on every import or drop, and the function list is shown.
- The empty project and the drop overlay say which files are accepted (PE: EXE, DLL, SYS; ELF; 32- and 64-bit) instead of milestone notes.

### Added — plugin API 1.2
- Theme tokens for effects drawn by the app: `effect.ambient` (`plasma`, `hellfire`, `crow`, `nebula`, `flames`, `fog`), `effect.particles` (`embers`, `sparks`, `dust`, `feathers`, `ash`), `effect.border`, `effect.density`, `effect.speed`, `effect.backdrop` (blur of the background behind the panels), `effect.window` (`acrylic`, `mica`: native window material), `color.effect.1..3`, plus `color.bg.aura3` and a theme `description`. `effect.pointer` is accepted for compatibility and has no effect. Themes remain data only.
- Commands `runtime.backend.cancel` and `runtime.host.check`; installation jobs report `phase`, `progress`, `steps`, `hint` and `restart_required`. Setting `theme_effects`.

## 1.0.0-beta.3 — 2026-12-12

### Changed — lean installation, extensions on demand
- **VAST ETHER installs its core functions only.** The CTF, IOC, export and reference plugins, the theme pack and the Mach-O and raw-code modules are no longer installed with the application; they are offered by the native source `github.com/dotbinKing/vast-ether-extensions` together with the Kernel Research Extension. Copies installed by earlier versions stay installed and can now be removed.
- **Get extensions** (Modules & Plugins): refresh the sources, see what the native source and your own sources offer (search, plugins/modules, categories, what each installs with and is used by), choose several, and install them with one confirmation that lists every package, permission and signer.
- **Installed extensions start switched off.** Activate them in the catalog or under Plugins / Modules; activating a plugin switches on the modules it needs. *Activate after installing* is available for those who prefer it.
- The installation folder holds the plugin SDK (`plugin-sdk\`: guide, Rust template, Python example) and the self-test's reference plugin (`selftest\`), which is not installed for use.

### Added — Kernel Research Extension (optional)
- **VAST ETHER – Kernel Research Extension** (`ve.plugin.kernel-research`): an installable plugin that unlocks the **Kernel Research workspace** (activity bar, *Open Kernel Research Workspace*). Not part of the installer; installed from the native source together with its modules:
  - `ve.module.kernel-linux` — bzImage/vmlinux/.ko: decompression (zstd, xz, lzma, gzip, lz4), symbols from kallsyms, `__ksymtab`, System.map or ELF, BTF (also split BTF of modules), IKCONFIG, DWARF types and lines, crash parsing, interface inventory, x86-64 memory layout.
  - `ve.module.kernel-windows` — drivers and ntoskrnl: dispatch routines, IOCTL codes, device SDDL audience, NDIS/WFP/WSK use, PDB symbols and types, bug checks, `!analyze -v`, kernel dump headers, Driver Verifier/KDNET/ETW plans.
  - `ve.module.debug-gdb` — GDB remote (QEMU gdbstub, KGDB): hardware/software breakpoints and watchpoints, registers, memory, stacks, threads, stepping, path recording.
  - `ve.module.debug-kd` (Windows) — KD/WinDbg through `kd.exe`: KDNET, serial pipe and crash dumps.
- **Workspace panels:** Overview (status, environments, images & symbols, instrumentation), Interface Explorer, Crash Analyzer, Debugger, Trace & Path Traveller, Memory Explorer, Fuzzing (syzkaller), Reports.
- **Interface Explorer:** operation tables, protocol handlers, netfilter hooks, ioctls, sysfs/procfs, Windows IRP dispatch and IOCTL codes, classified by reachability (remote, guest, adjacent, local, physical, privileged) and authentication; network-reachable pre-authentication entry points are listed first, with a graph view and the number of functions each handler reaches.
- **Test environments:** QEMU started by VAST ETHER (no network unless chosen, disposable disk, GDB stub on 127.0.0.1, stop at reset, snapshots over QMP), Hyper-V, VirtualBox and VMware VMs with KDNET or serial debugging. Containers are used only for helper work (an instrumented kernel build, `--network none`), never as a kernel test system.
- **Instrumentation:** KASAN, KCSAN, KMSAN, UBSAN, lockdep, KCOV, KFENCE, kmemleak, KGDB detected from the kernel's configuration or symbols; configuration fragments with conflicts checked; Driver Verifier and ETW plans for Windows.
- **Crash Analyzer:** kernel logs, oopses, sanitizer reports, syzkaller reports and Windows dumps; grouped by signature, rated, and marked when a network-reachable entry point is on the stack; console output of running environments is scanned automatically.
- **Path Traveller:** recorded debugger paths, ftrace (function, function_graph), KCOV/rawcover PCs and ETW traces; step forward/backward and over calls, follow in the CFG, disassembly, pseudocode or hex, coverage on the CFG.
- **Seamless navigation:** every frame, handler, register and trace event opens in the disassembly, the control flow graph, the hex view or the Path Traveller of the matching binary; all results are project records (`ve.kernel/1`) saved with the project.
- **Reports** in Markdown and HTML with environment, command lines, hashes, instrumentation, attack surface, crash groups, traces and sessions.

### Added — plugin API 1.1
- Manifest `[[dependencies]]` (id, version requirement, optional, platforms, purpose) with dependency resolution on install: one confirmation lists every package, permission and signer. A module that a plugin needs cannot be removed.
- `contributes.workspaces`, hooks `kernel.command`, `kernel.platform` and `debug.session`, persistent sessions (`session.open`/`session.call`/`session.close`, SDK `serve`).
- Signed-update continuity: a signed package is updated only by a package of the same key (unless explicitly allowed).
- Overlay symbols (`symbols.overlay.get|set`): symbols from another file named into a binary and kept with the project.
- `vether plugin sign-file` (signs `SHA256SUMS` for releases); `vether plugin index` lists dependencies.

### Added — updates
- **Update button** next to the extension sources and *Check for VAST ETHER Updates…*: checks `github.com/dotbinKing/vast-ether/releases` at start when online (switch in Settings), downloads the new setup, verifies its SHA-256 against `SHA256SUMS` (and the publisher signature when present) and installs it over the current version. Projects, settings and extensions stay untouched.
- **Update all** for installed extensions from their sources.

### Added — patching
- **Save Patched Binary** (*File → Save Patched Binary*, Ctrl+Alt+S) writes `<name>_patched.<ext>` next to the original; *Save Patched Binary As…* chooses the place.

## 1.0.0-beta.2 — 2026-12-06

### Added — isolation backends for dynamic analysis
- **Isolation Backends** panel (*Settings → Isolation…*, *Manage backends* in the launcher): one card each for Hyper-V, QEMU, VirtualBox, VMware, Docker, Podman, bubblewrap and WSL2 with detection and version, a switch, configuration and status. Switched-off backends are neither checked nor offered. Commands `runtime.backends` and `runtime.backend.install`.
- **One-click installation** of missing virtualization software through official channels only (winget, `wsl --install`, the Hyper-V Windows feature, pkexec with apt/dnf/zypper/pacman, Homebrew). Every command is shown before anything runs; progress and the log appear on the card; audited. Nothing is bundled.
- **Combinations:** a Linux VM (QEMU, Hyper-V, VirtualBox, VMware) or WSL2 with bubblewrap, Docker or Podman inside (`StackedProvider`, protocol op `nest`). Two independent boundaries; verified with a QEMU VM plus bubblewrap, and bubblewrap or Docker inside an outer agent.
- **Automatic choice** in the Session Launcher: ranks every available option for the binary's format and the network policy, recommends the strongest (VM with sandbox inside first), and shows layers, reasons and a strength meter. Local execution is never chosen automatically; every option stays selectable.
- VMs from the UI: QEMU guests (kernel + initramfs, or a disk image in `-snapshot` mode), VirtualBox and VMware VMs (snapshot revert, NIC detached), Hyper-V Linux guests over the internal agent switch.
- The QEMU guest builder includes bubblewrap by default.

### Added
- The official publisher key of the native source (dotbinKing, key id `47769a0b7b49abaf`) is built in: packages it signs show *trusted key* without trusting the key by hand.

### Changed
- Binary Diff: the function list uses the full width until a function is opened.

## 1.0.0-beta.1 — 2026-12-05

First public beta. VAST ETHER is now licensed under the **PolyForm Noncommercial License 1.0.0**: free for noncommercial use; commercial use needs a separate license from Marlon Ciesielski.

### Added — analysis modules
- **Capability Detection** (`ve.analysis.capabilities`, crate `ve-capa`, panel *Capabilities*, command `capabilities.scan`).
  - 84 built-in rules over APIs, strings, constants and code characteristics, mapped to MITRE ATT&CK and MBC, with matching functions and evidence.
  - Own rules as TOML files in `<config>/rules/`.
- **Binary Diff** (`ve.analysis.diff`, crate `ve-bindiff`, panel *Binary Diff*, commands `diff.binaries` and `diff.function`).
  - Function matching by name, masked instruction hash, structure, call graph and similarity.
  - Lists identical, changed, added and removed functions and aligns changed functions instruction by instruction.

### Added — dynamic analysis module
- **Unpacking Analysis** (`ve.runtime.unpack`, panel *Unpacking*, commands `runtime.unpack` and `runtime.unpack_import`).
  - Finds code restored in memory at run time: executable memory that no file backs, changes to executable, execution and data use inside the region, decodable code, embedded PE/ELF.
  - Carves unpacked programs; mapped PE images are converted back to file layout with their real load address.
  - Imports the result for static analysis.

### Added — plugins
- **IOC extractor** (`ve.plugin.ioc`): URLs, domains, IPs, e-mail, Tor addresses, paths, named pipes, registry keys, hashes and wallets (BTC/ETH/XMR); exports CSV, JSON and STIX 2.1.
- **Disassembler export** (`ve.plugin.export`): scripts for IDA Pro, Ghidra, Binary Ninja and rizin/radare2, and an x64dbg database, rebased automatically.
- Plugin results can carry files (`data.files`), shown with *Copy* and *Save…* (command `export.save_text`).
- `binary.analyze` input now includes user labels and comments (with `project_read`) as well as the image base and entry point.

### Added — signing
- `vether plugin sign` signs existing packages.
- `tooling/publisher/sign-extensions.ps1` creates the publisher key on the publisher's own computer, signs the packages and rebuilds `index.json`.
- Built-in publisher keys are trusted automatically (`publisher.rs`).

### Changed
- License: PolyForm Noncommercial 1.0.0, also shown in the installer and in *About*.
- The Galeikan plugin template is no longer shipped; it returns together with the Galeikan language release.
- Version 1.0.0-beta.1.

## 0.10.0-alpha.1 — 2026-12-05

Obfuscation detection and resolution.

### Added
- **Obfuscation module** (`ve.analysis.obfuscation`, new crate `ve-deobf`, panel *Obfuscation*, commands `obfuscation.scan` and `obfuscation.apply`). It detects, displays, notifies and resolves common techniques:
  - **Packers and protectors**: UPX, VMProtect, Themida, ASPack, MPRESS and others, by section names, marker and entropy.
  - **Virtualised code**: byte-driven dispatch in a loop.
  - **Control-flow flattening**: the state variable, the state → block table, the original edges, and patches that jump straight to the real successor.
  - **String encryption**: decoded strings, from bounded interpretation of the decoder on the file's static data.
  - **API hashing**: hashes of about 400 API names with ROR-13 (including the Metasploit variant), DJB2, FNV-1a, CRC32, SDBM, Jenkins and Murmur3; PEB reads; hash loops.
  - **Opaque predicates**: branches with a constant outcome on randomized and targeted states.
  - **Anti-disassembly**: overlapping instructions, `jz`/`jnz` pairs, constant branches over junk bytes.
  - **Hidden control transfers**: `push X; ret` and get-PC thunks.
  - **Mixed boolean-arithmetic**: simplified to an equivalent expression.
  - **Stack strings**, **Base64/hex data**, **self-modifying code**.
- **Notification after analysis** with a *Show* action. Glowing or pulsing activity-bar icon. Finding dots in the disassembly. Obfuscation level in *Insights → Overview*.
- **Resolved values become comments** (`deobf: …`), and patches go through the patch engine (reversible).
- **Hover explanations** for every technique; ATT&CK T1027.
- The IR evaluator gained read-only backing memory, zero ranges and randomized memory, used for bounded interpretation (still no I/O, no system calls).
- Toasts can carry an action button.
- Test fixture `tests/fixtures/obfuscation` (ELF and PE) with one function per technique.

### Precision
- No finding of warning level on any of the 96 other test binaries (compiler start-up code, `-O2`, hardened builds, PE, DLLs).
- Opaque predicates are only reported when the condition depends on input through a product or quotient. Linear comparisons cannot be decided by sampling, so they are left out.

## 0.9.0-alpha.2 — 2026-12-03

### Fixed
- **Heap analysis on Linux sees `memcpy`, `strcpy` and the other glibc string and memory functions.**
  - Cause: glibc exports them as IFUNCs (a resolver picks an optimised variant), so a breakpoint on the export never fired.
  - Fix: the agent now finds the program's PLT stubs and watches the calls there. Copies past the end of a heap block are reported on Linux too; the end-to-end test catches `memcpy` writing 37 bytes into a 16-byte block.
  - Not covered: calls compiled with `-fno-plt` and copies the compiler inlined.
- `vether plugin index` lists only the platforms whose program is in the package; theme-only plugins are listed as `any`.


## 0.9.0-alpha.1 — 2026-12-03

Extensions from GitHub, installable modules, heap analysis, goal-directed
analysis, themes and signals.

### Added
- **Extension sources** (*Modules & Plugins → Sources*): install modules and plugins with one click.
  - The native source is the GitHub account `dotbinKing`. Users can add other GitHub accounts and `ve.extension-index/1` indexes (https or a local folder for offline mirrors).
  - Descriptions come from the README. Downloads are checked against the published SHA-256, then go through the usual package checks.
  - Sources are read only on *Refresh* or *Install*. They can be restricted by policy (`sources.*`).
  - New CLI command `vether plugin index <folder>` writes the index for a repository `<account>/vast-ether-extensions`.
  - Guide: `docs/EXTENSION_SOURCES.md`.
- **Installable modules** (`kind = "module"`): extend the core out of process, with the same packaging, signatures, quotas and sandbox as plugins, listed with the built-in modules.
  - New module hook `format.load` for file formats.
  - Shipped: **Mach-O** (x86-64/arm64, universal binaries) and **raw code / shellcode** (x86-64/x86, base address from the file name).
  - Commands: `module.install`, `module.remove`.
- **Heap analysis** (native module `ve.runtime.heap`, launcher option *Heap analysis*, panel *Heap*).
  - The agent now reports return values of watched calls (`->ret` specs, event `api_return`) on Linux and Windows, matched by stack pointer so recursion works.
  - The analysis rebuilds every block's life and reports double free, invalid free, use after free (freed memory passed to a call), copies past the end of a block, and leaks, with a live-bytes timeline, allocation sites and a block list.
  - Command: `runtime.heap`.
- **Insights** (goal-directed analysis): choose a goal and get a ranking with the evidence for each candidate.
  - Goals: overview, CTF flag/password check, network/C2, crypto, persistence, anti-analysis, injection, input handling.
  - Results: ranked functions with evidence (APIs, strings, constants, code shape), matching strings, and notable features (W+X or high-entropy sections, TLS callbacks, odd entry point, hidden imports, embedded executables, overlay, algorithm constants, URLs, flag-like strings).
  - Commands: `insight.goals`, `insight.analyze`.
- **Themes**: Crystal Clear (white, translucent glass), Rage (red/orange on black), Green Goblin (emerald glass, violet accents).
  - New theme tokens: `effect.blur` (glass), `effect.glow` (signal strength), `color.bg.aura1/2` (background light).
  - Theme and appearance changes apply at once in detached windows on other monitors.
  - The WCAG contrast check now composites translucent surfaces.
- **Signals**: glowing and pulsing marks with one vocabulary (critical, warning, ok, active).
  - Applied to risky calls in the disassembly and imports (risk table of ~200 APIs in 13 categories), open critical/high findings, heap problems, Insights candidates, running jobs and module/plugin state.
  - *Reduce motion* keeps the glow and stops the pulsing.
- **Hover explanations**:
  - Function names (lists, disassembly headers, call targets, Insights) show the automatic explanation: likely purpose with reasons, risky calls.
  - API cards show their risk signal.
  - New instruction entries: port I/O and the VMware backdoor, MSRs, barriers, vector shuffles/compares, `sidt`/`sgdt`/`str` (Red Pill), `vmcall`, `pushf` trap flag, BMI and more.
- **Plugins**:
  - **CTF helper** (`ve.plugin.ctf`): flag patterns, Base64/hex/ROT13/reversed encodings, single-byte XOR brute force; rebuilds character-by-character checks, stack strings and XOR keys from a function.
  - **Visual plugins**: `[contributes] themes`, no program needed. Example: **Neon theme pack** (Neon Noir, Amber Terminal).
  - **Galeikan plugin template**: interpreter-based entry, active once `galeikan` is on `PATH`.
  - Hook output may carry a free `data` object.
- Command palette and activity bar: *Insights*, *Heap analysis*.


## 0.8.0-alpha.2 — 2026-12-03

Fixes from the first Windows test, at-rest encryption, credits.

### Fixed
- **Detached windows could not be closed** on Windows (neither the window's X nor "Return to main window"). The close handler needs the `core:window:allow-destroy` permission, which was missing.
- **Graph zoom with mouse wheel or touchpad** did not reach the graph on some web views. The wheel is now handled at window level by pointer position (an overlay as event target no longer blocks it). Pinch zoom works on touch screens too.
- **Built-in plugins were not shown** after installation: packages shipped in `plugins\` are now installed on first start, updated with the application, and always listed. They can be switched off, not removed. Ones that cannot run on the computer are listed with the reason.

### Added
- **Modules & Plugins** panel (activity bar): a *Modules* tab with all built-in modules, grouped into binary formats, architectures, analysis and dynamic analysis, each with a switch. Plugins are on the second tab.
- **At-rest encryption** of the application databases (knowledge base, state snapshots, experiments), on by default: ChaCha20-Poly1305 via SQLite3 Multiple Ciphers, with the key DPAPI-protected. Existing data is migrated, exports stay plain, there is a switch in *Data & Privacy*, the policy field `data.require_database_encryption` enforces it, and the self-test checks it. Commands: `data.encryption`, `data.encryption.set`.
- **Credits:** "Created by Marlon Ciesielski" in *Settings → About*. The same name appears as installer publisher, copyright and package author.

## 0.8.0-alpha.1 — 2026-11-30

Milestone M8: a coherent platform: plugins, policy, interchange, operations and release quality. Unmet release criteria are listed in the [M8 report](docs/milestones/M8-report.md).

### Added
- **Plugin SDK** (`ve-plugin`, `ve-plugin-sdk`):
  - Out-of-process protocol `ve.plugin/1` (one process per call, JSON over stdin/stdout, any language).
  - Strict `plugin.toml` manifest; semantic-version compatibility (protocol major/minor, host requirement, hooks, platform entry).
  - Capability permissions; sensitive ones (`filesystem_read`, `network`) are never granted silently.
  - `.vplugin` packages with per-file hashes, digest, Ed25519 signatures and path rules; trusted publisher keys.
  - Install, update (with rollback), enable/disable, remove.
  - Quotas: time, memory via the `vether plugin-sandbox` launcher, output, input. Auto-disable after 3 faults.
  - Conformance suite (`vether plugin check`); tooling `vether plugin keygen|pack|inspect`.
  - Reference plugins (Rust entropy, Python API risk) and a Rust template.
- **Hooks** `function.analyze` and `binary.analyze`, with input built from the session and limited by grants. Plugin comments can be saved into projects.
- **Enterprise policy** `ve.policy/1`:
  - Sources: machine, user or env. Read-only; unknown fields rejected; an invalid file locks down.
  - Governs plugins, remotes (HTTPS, host allow-list, commands, publishing), bundles (encryption, binaries), retention, update checks, crash reports and the audit log.
- **Audit log**: hash-chained, with verification, export and retention pruning that keeps a checkpoint. It covers plugins, remotes, exchanges, experiment and project imports/exports, restores, data export/deletion and settings.
- **Data controls**: inventory by category, export (tokens excluded), per-category deletion; opt-in local crash reports.
- **Project interchange**:
  - Bundles `ve.project-bundle/1` with provenance and privacy controls (binaries, notes, history, runs, research, findings, layout, path and user-name redaction, binary selection), with optional Argon2id + XChaCha20-Poly1305 encryption.
  - Automatic backups before overwriting a project, with restore.
  - Read-only migration preview (`project.inspect`).
  - Project reports: Markdown, HTML with evidence navigation and a CSP, JSON with reproducibility data.
- **Updates**: `update.check` verifies Ed25519-signed `ve.update/1` manifests from trusted keys; nothing is installed automatically.
- **Windows and workspace**:
  - Detachable panel windows (Tauri windows or browser pop-ups) with selection and refresh sync, geometry and monitor tracking, restore after restart.
  - Named workspace presets.
  - Density (comfortable/compact), interface scale, reduced motion, always-visible focus.
  - First-run welcome guide.
- **UI**: *Plugins*, *Data & Privacy* and *Bundles & Reports* panels; Settings sections for appearance, windows, plugins and privacy.
- **Quality**:
  - E2E scenario for M8 (plugins, privacy, bundles, report, detached window and restart, presets) with axe-core WCAG A/AA checks and a frame-time budget.
  - Backend acceptance tests for plugins, policy, audit, bundles and data.
  - Load test (113 binaries, 44 000 functions).
  - Theme contrast test (WCAG AA).
- **Docs**: user manual, admin guide, developer handbook, plugin SDK guide, troubleshooting, support matrix, threat model, release checklist; sample projects (`samples/`).
- **Installer**:
  - New component *Plugin SDK, reference plugins and samples*.
  - Code-signing hook `VE_SIGN_CMD`.
  - Tauri capability for detached windows.
  - `vether serve --config-dir`.

- **OS sandbox for plugins**, following the grants. On Linux: a network namespace without `network`, or Landlock TCP rules where user namespaces are off; Landlock file rules without `filesystem_read`. On Windows: AppContainer, experimental and opt-in via `plugins.windows_appcontainer`. Policy `plugins.require_os_sandbox` refuses unconfined runs. The Plugins panel shows what applies.

- **Self-test** (`vether selftest`, *Settings → Self-test*, command `diag.selftest`). It runs the main workflows on the target machine with temporary data: PE import and analysis, CFG, decompiler, vulnerability scan, the reference plugin in its OS sandbox, an experiment on a worker process, encrypted bundle round trip, report, policy and audit. The result is written as JSON and Markdown for release acceptance.
- Plugin compatibility now also checks that the entry program for the current OS is in the package or on `PATH`. A package built for another OS is rejected at install with the reason; the self-test found this case.

### Changed
- Obsidian and Light themes: `text.faint` raised to meet WCAG AA (4.5:1).
- Disabled plugin cards are hatched instead of faded, so their text stays readable.

### Fixed
- Command palette: choosing a command with Enter passed the same key press on to a confirmation dialog the command opened, so it confirmed or cancelled itself (e.g. *New Project* with unsaved changes silently did nothing). Commands now run after the key event.
- Command palette: in command mode, commands are listed before symbol matches. Enter used to jump to a function instead of running the command once a binary was loaded.
- Job manager reported `completed` before the result was stored, so a caller polling the status could read "not analysed yet". This was seen as an intermittent experiment failure.

## 0.7.0-alpha.1 — 2026-11-30

Milestone M7: experiment framework, validation and benchmarking.

### Added
- **`ve-experiment` crate**:
  - Versioned schemas (`ve.experiment/1`, `ve.worker/1`, `ve.experiment-bundle/1`) with content-addressed, immutable definitions, a deterministic plan with derived seeds and environment fingerprints.
  - SQLite repository with resume after interruption.
  - Control plane: parallelism limits, retries with reason codes, quotas (runs, total wall time, memory), dataset hash verification, cancellation.
  - Statistics: CI, Welch test, Cohen's d, weak-claim flags.
  - Baselines, regression gates, reproducibility analysis, execution comparison and artifact diffs.
  - Reproducibility manifests, CSV, Markdown reports with SVG charts.
  - Portable bundles with checksums.
  - Validation loops with fixed stopping rules.
- **Worker processes** (`vether worker`): one process per run, with an OS memory limit (RLIMIT_DATA on Linux, a Job Object on Windows) and self-measured CPU time and peak memory.
- **Tasks**: analyze, detect (scored against ground truth by class or CWE), explore (strategies under equal budgets), decompile, differential (functions and findings between versions).
- **Built-in datasets** (`benchmarks/`, installed with the new *Benchmark datasets* component):
  - `ve-vuln-fixtures`: 54 labelled items
  - `ve-versions`: 20 version pairs
  - `ve-core-samples`
  - Directory import with labels from `labels.json`, sidecar files or `CWE<n>` names, plus provenance and licence.
- **Self-registered remotes**:
  - Workers over HTTP(S) (`vether worker-serve`) or as a command (WSL, SSH, containers).
  - Result exchanges (`vether exchange-serve`) to publish, list and fetch bundles.
  - Tokens stored with DPAPI on Windows and never returned to the UI.
  - Offers on submissions, plus a reserved marketplace protocol and `Marketplace` trait, so buying results can be added later; it is not implemented yet.
- **31 commands** (`dataset.*`, `experiment.*`, `remote.*`, `exchange.*`) and the `experiment.progress` event.
- **UI**:
  - Panels: Experiment Builder, Run Queue, Benchmark Dashboard (KPIs, charts with CI and samples, detector quality), Comparative Metrics, Regression Explorer (trends, gates, validation loop), Reproducibility Inspector (environments, seeds, artifact diff) and Remotes.
  - An activity bar entry and help entries.

### Changed
- `ve-foundation::process` measures CPU and peak memory and limits worker memory.
- Layout version 10.

### Fixed
- Evidence Inspector, PE views and Disassembly could crash ("Maximum update depth") when no project was open: an unstable empty-array selector.

## 0.6.1-alpha.1 — 2026-11-28

Usability and detection release on top of M6.

### Added
- **“What does this function do?”** (`analysis.explain_function`):
  - Plain-language summary of any function: size, loops, callers, what its calls do (grouped as file, network, process, crypto, …), strings and known algorithm constants (MD5/SHA, CRC-32, FNV, djb2, TEA, Murmur, ChaCha).
  - Purpose guesses with confidence and the facts behind each, risky calls and “worth a look” hints.
  - Shown in Properties, as a collapsible chip on the control flow graph, and from the disassembly context menu.
  - 30 more API explanations (getline, getopt, strlcpy, posix_spawn, OpenSSL digests, WSASocket, LogonUser, NtSetInformationThread, …).
- **Where to start** on the overview:
  - A guided six-step workflow (pick, read, whole program, scan, mark, patch/export), each step with one button and a done state.
  - A ranked list of interesting functions (`analysis.interesting`) with the reasons for each.
- **Back to the whole binary**:
  - Breadcrumbs (binary › function) and a “Whole binary” button on the control flow graph.
  - The call graph of all functions opens centred on the current function, with its callers and callees lit up. The palette command “Show Whole Binary” does the same.
- **Graph zoom**:
  - Mouse wheel, touchpad scroll and pinch (ctrl+wheel) zoom towards the pointer with normalised speed, also in WebView2.
  - `+`/`-`/`0` keys, and a zoom indicator with −/+ buttons.
- **Highlights**:
  - Coloured markers on byte ranges, stored in the project (annotation kind `highlight`).
  - Hex view: drag or shift+click to select, a six-colour palette in the toolbar and context menu, `H` highlights the selection and `Shift+H` removes it, copy selection as hex.
  - Disassembly: highlights show as tinted rows; shift+click selects a row range; `H` / `Shift+H`.
  - Highlights are listed in Research Notes.
- **Animations**:
  - Jump targets flash in disassembly and hex.
  - Graph selections pulse, and the edges of the selected node animate.
  - New highlights and patches glow in; panels fade in.
- **Quick patches** (with preview and explanation in the patch dialog):
  - Always take / never take a branch.
  - Skip a call, or skip it with result 0 or 1.
  - Make a function return 0 or 1.
  - Patched bytes are marked in hex (orange) and disassembly (gutter dot, tinted bytes).
- **Nine new detectors**: `unchecked_return` (CWE-252/273/690), `weak_random` (CWE-338), `weak_crypto` (CWE-327/328), `permissions` (CWE-732), `temp_file` (CWE-377), `path_traversal` (CWE-22), `search_path` (CWE-427), `off_by_one` (CWE-193), `termination` (CWE-170).
  - Nine new weakness classes and CWE catalogue entries.
  - Nine new fixture pairs: 7 ELF, 2 PE.

### Changed
- The decompiler resolves register-indirect import calls (`mov rax, [slot]; call rax`), so PE files built by MinGW or MSVC debug builds show Windows API names in pseudocode and to the detectors.
- Detector accuracy at -O0 is 21/21 with 0 false positives on fixed builds (was 13/13); PE 6/6.

### Fixed
- The bounds detector no longer reports `strncpy(buf, src, sizeof buf)` as an overflow when the decompiler split `buf[sizeof buf - 1] = 0` into its own variable.
- The hex view scrolls back to the cursor when its tab becomes visible again.
- The graph's “keep selection in view” used the first graph on the page instead of its own.

## 0.6.0-alpha.1 — 2026-11-28

Milestone M6: knowledge base, unified analysis graph and state DB.

### Added
- **`ve-knowledge` crate** (depends only on `ve-foundation`):
  - Canonical, content-derived IDs for binaries, functions, blocks, instructions, APIs, libraries, runs, events, states, explorations, findings, campaigns, CWEs and projects.
  - Typed nodes and 19 edge kinds; every edge and claim carries tool, version, origin (static/dynamic/derived/manual), confidence, scope and evidence.
  - Static and dynamic assertions of the same relationship stay separate edges; disagreeing properties are kept as conflicting claims.
  - Content-addressed, checksum-verified evidence artifacts.
  - Idempotent, versioned ingests in one transaction each; referential checks; ordered schema migrations (V1 → V2).
  - Indexed, bounded, cycle-safe queries: search, node detail, paged edges, neighbourhoods, function view across CFG/calls/runs/taint/findings, provenance timeline.
  - Function fingerprints (`structure`, `calls`, `name`), cross-project matches with explicit evidence, library candidates; saved queries; retention (forget scope, prune runs, sweep unreferenced artifacts).
  - `ve.graph/1` export/import with schema version, counts and body checksum, verified before writing.
  - **State DB**: immutable states as full snapshots or zlib-compressed deltas, path predicates, environment metadata, ancestry, per-step checksum verification on restore, diff, pinning, quota eviction by whole groups, GC with verification.
- **`kb.*` and `state.*` commands** (17) in `ve-services::knowledge`. They ingest M2 analysis, version links, DLL links, M3 runs (coverage, APIs, crashes, breakpoint register snapshots), M4 taint and exploration checkpoints, and M5 findings, evidence and campaigns.
- **UI**: Knowledge Explorer, Graph Workspace (progressive expansion, origin-coded edges), Evidence Inspector (claims, conflicts, “why?” per relationship, jump to code), Provenance Timeline, Cross-Project Search, State Diff. All share one selection. Activity bar entry, palette commands, beginner explanations for the new concepts.
- Docs: `docs/KNOWLEDGE.md`, M6 report and gap assessment, API section.

### Changed
- Workspace layout version 9 (new knowledge panels); saved layouts are reset once.
- Updated binaries never inherit results: they are linked to earlier versions by `version_of` / `similar_to` edges with evidence.

## 0.5.0-alpha.1 — 2026-11-28

Milestone M5: vulnerability research and safe reproduction for authorized binaries.

### Added
- **`ve-vuln` crate** with the versioned finding model `ve.finding/1`:
  - `Finding`, `Evidence`, `Hypothesis`, `Reproduction`, `MitigationObservation`, `ConfidenceAssessment`.
  - CWE mapping, binary hash, function/address, input provenance, root cause, impact, limitations and remediation.
  - Fingerprint de-duplication that keeps every independent evidence item, and confidence with stated reasons.
  - `exploitability` is always `not_assessed`.
- **10 static detectors** on decompiled functions (`ve_decompile::lower_function`, a new analysis API):
  - stack/heap buffer overflow, out-of-bounds index, use after free, double free, allocation-size integer overflow;
  - untrusted length fields, uninitialised locals, format strings, command injection, TOCTOU, races, hard-coded credentials.
  - Input provenance follows callers (`argv[k]`, stdin, files, network, environment).
  - Measured on 13 vulnerable programs and their fixed builds (`tests/fixtures/vuln`): 13/13 found at -O0 with 0 false positives on the fixed builds; 11/13 at -O2; 4/4 on PE builds.
- **Crash and sanitizer triage** (`vuln.triage`):
  - Parses AddressSanitizer, UndefinedBehaviorSanitizer, MemorySanitizer, ThreadSanitizer, LeakSanitizer and glibc / stack-protector / fortify aborts.
  - Classifies plain crashes from the signal, fault address and faulting instruction (e.g. a faulting `ret` is a corrupted return address).
  - Links findings across builds (sanitizer build ↔ release build).
- **Mitigation matrix** (`vuln.mitigations`, `ve.mitigations/1`):
  - PE: ASLR, DEP, CFG, SafeSEH, /GS, CET.
  - ELF: PIE, NX, RELRO partial/full, canaries, FORTIFY_SOURCE, CET IBT/SHSTK.
  - Runtime observations from isolated runs.
  - Gaps, evidence and a caveat for every row; findings show the mitigations relevant to their class.
- **Validation campaigns** (`vuln.validate.*`, `ve.validation/1`):
  - Closed loop: hypothesis → generated non-destructive test cases → isolated run → observation → classification → revised hypothesis.
  - Delta-debugging minimisation of the reproducing input, a stability re-run, then a run against a patched build: fixed, still vulnerable (regression) or new crash.
  - Budgets (attempts, minimisation attempts, time per run, total time, input size) and an authorization scope (builds by SHA-256, provider, network none); every run plan is checked against the scope.
  - Isolated providers only; one explicit consent per campaign.
  - Verdicts `confirmed` / `not_reproduced` / `inconclusive` / `invalid` update the finding.
- **Reports** in JSON (`ve.vuln-report/1`), Markdown and self-contained HTML (`vuln.report`), with evidence links (runs, events, addresses), validation results, mitigations with caveats and uncertainty.
- **UI**:
  - **Findings Workbench** with tabs Overview, Evidence Timeline, Reproduction Status and Fix Verification, plus the mitigations relevant to the finding.
  - **Mitigation Matrix** and **CWE Explorer** panels.
  - **Triage** button in the Behavior panel; palette commands; activity-bar entry.
  - Beginner explanations for the new concepts.
- 14 `vuln.*` commands; project schema 6 (`vuln_records`).
- Fixtures `tests/fixtures/vuln`: 13 programs, each in a vulnerable and a fixed build, plus -O2, ASan+UBSan, a hardened build and mingw PE builds; `build.sh`.

### Changed
- Sanitizer builds (`__asan_init`, `__msan_init`, `__tsan_init`) run without the agent's address-space rlimit in container and VM providers (the provider's memory limit still applies); the run plan says so.
- Decompiler prototype database: `access`, `stat`, `lstat`, `chmod`, `unlink`, `rename`, `popen`, `execl(p)`, `gets`, `WinExec`, `ShellExecuteA`.
- Layout version 8 (Findings, Mitigation Matrix, CWE Explorer).
- Run notifications are suppressed while a validation campaign runs (its results appear in the Findings panel).

## 0.4.0-alpha.3 — 2026-11-28

Deeper dynamic analysis, explanations for beginners, interactive graphs, libraries (DLL / .so).

### Added
- **System-call tracing** (Linux agent, `ve.agent/1` collector `syscalls`): every system call with decoded arguments (paths, flags, `mmap`/`mprotect` protections, socket addresses, signals, buffers), result, `errno` name, category, heuristic call stack and the calling code address; noisy calls (`futex`, `clock_gettime`, …) are only counted (`syscall_quiet`). Per-process `syscall_stats` at exit.
- **Memory dumps at exit** (`memory_dumps`, Linux and Windows agents): writable+executable regions and executable memory not backed by a file (scope `suspicious`), optionally the mapped main image (`executable`) or all private memory (`private`), with size budgets. A dump can be imported as a new binary and analysed statically (`runtime.dump.import`).
- **Behavior report** (`ve.behavior/1`, `runtime.behavior`): rules over system calls and API calls — discovery, credential access, sandbox/debugger checks, persistence, dropped and executed files, shells, fileless execution, listeners and connections, W→X memory, process injection, privilege changes, mass file changes and more — each with severity, ATT&CK reference, a plain-language explanation and the evidence events; plus files, network, processes, commands, memory, dumps, registry and system-call statistics. New **Behavior** panel; event details drawer in the timeline.
- **Explanations for beginners**: a knowledge base of ~460 entries (C/POSIX and Windows API functions, concepts, instructions and registers, sections, file formats, protections, ATT&CK techniques). Hover a function, instruction, register, section, import or protection for a short explanation; right-click → *Explain* (or F1) opens the full article in the new **Explain** panel, with what it means in *this* binary. Every panel has a **?** help. Can be turned off in Settings (*Explanations on hover*).
- **Graphs**: zoom with mouse wheel / touchpad pinch, nodes can be dragged freely, *Reset layout* next to *Fit view*.
- **Libraries (DLL / shared object)**: image kind detection (`image_kind`: executable / library / driver), DLL badge and *Exports* on the overview; libraries open on their exports; DLL entries are named `DllEntryPoint` (drivers `DriverEntry`) and decompiled with `DllMain`'s parameters (`hinstDLL`, `fdwReason`, `lpvReserved`; also `WinMain`, `DriverEntry`, `ServiceMain`).
- **Cross-binary links** (`project.links`): a program's imports are resolved to the exports of libraries in the same project — *→ vedemo.dll* in the imports list and *Open implementation in …* in the disassembly context menu jump straight into the library; exports show how many project binaries use them.
- **Dynamic analysis of libraries**: the agent hosts the library inside the isolated guest (`--library-host`: Windows `LoadLibraryW` + `GetProcAddress`, Linux `dlopen` + `dlsym`), which runs `DllMain` / the constructors and optionally calls one export — arguments as integers or strings, or rundll32 style. Coverage, breakpoints and dumps treat the library as the main image. Launcher section *Library host*; `runtime.prepare` field `library`.
- Project renaming: click the project title on the overview, double-click the project chip, or F2 (`project.rename`).
- Fixtures `tests/fixtures/dll` (DLL + EXE, `.so` + program) and `tests/fixtures/runtime/rt_behavior`.

### Changed
- Overview typography and cards scale with their size (container queries); long names no longer overflow.
- Layout version 7 (Behavior, Explain panels).

### Fixed
- Saving a project under a new file name, or opening it, now adopts the file name when the project still had the default name or the name of the previous file; renaming in the app persists.
- Switching the active binary resets the cursor and history (stale addresses from the previous binary were shown).
- Syscall statistics and dumps were taken when the first worker thread ended instead of when the process exited.

## 0.4.0-alpha.2 — 2026-11-23

Usability release on top of M4: pseudocode, in-place patching, easier clean-up.

### Added
- **Decompiler** (`ve-decompile`, `ve.decompile/1`) and **Pseudocode** panel (F5): C-like pseudocode from the lifted IR with structured control flow (if/else, while, do-while, break/continue, `&&`/`||`; `goto` only where the graph is irreducible), comparisons recovered from flags (also across blocks), stack slots and register webs as variables, calls with convention-derived arguments, string literals, globals and indexed accesses. Variables get names from a prototype database (~130 libc/POSIX/WinAPI functions: `dst`, `src`, `size`, `fd`, …), usage (`i`/`j` loop counters, `ptr`, `count`, `total`, `result`), callee names (`<callee>_result`) and `main(argc, argv)`. Every statement carries its instruction address — as an aligned `// 0x…` comment (default), a gutter column, or hidden — and the view is synchronised with the cursor in both directions.
- Variable renaming in the pseudocode (double-click or N), stored in the project; function labels apply as well.
- Commands `analysis.decompile` and `analysis.decompile_rename`.
- Right-click patching in every code and data view: Disassembly, Pseudocode, Control Flow Graph, IR, Hex and Strings offer *Patch Instruction*, *NOP*, *Invert Branch*, *Edit Bytes*, *Write String*, *Write Integer* and *Revert Patch Here* (opens the preview dialog at that location).
- Overview: artifacts (binaries) and recent projects can be removed in place — remove a binary from the project, remove a recent entry, or delete a project file (to the recycle bin by default) after a confirmation dialog. Commands `binary.remove`, `project.recent.remove`, `project.delete`.
- Navigation: breadcrumbs (binary › section › function › address) with one-click switching between Disassembly, Pseudocode, CFG and Hex; hover previews of call targets (signature and first pseudocode lines); right-click on *Back* lists recent locations.

### Changed
- Local execution (`local_debug` provider) is no longer blocked by the network check once the user has explicitly confirmed it: the run proceeds, the warning is shown in the consent dialog and run manifest, and the decision is recorded in the audit trail. Isolated providers still fail closed.
- Layout version 6 (Pseudocode panel next to Disassembly).
- Research Notes no longer list decompiler variable names.

### Fixed
- Panels opened by shortcut (e.g. Ctrl+, for Settings) could fail to appear when the saved layout finished loading before the workspace subscribed to it.

## 0.4.0-alpha.1 — 2026-11-22

Milestone M4: advanced program analysis and research engines.

### Added
- `ve-dataflow`: CFG over `ve.ir/1`, dominators and dominance frontiers, SSA (phi placement, renaming), liveness, reaching definitions, stack/global abstract interpretation with an `AliasAnalysis` interface (`stack-global/1`), interprocedural function summaries, taint analysis (sources, sinks, sanitizers, memory propagation); precision labels on every fact.
- `ve-symex` (`ve.symex/1`): symbolic expressions and simplifier, SMT-LIB2 backends (external process, none), solver front-end with trivial decisions, independence slicing, canonical cache and metrics (`unknown`/`timeout`/`error` separate), byte-granular symbolic memory, explorer with DFS/BFS/coverage/seeded-random strategies, budgets, loop/depth/call bounds, subsumption, state merging, validated assumptions with provenance and attribution, explicit prune reasons and completeness boundaries, checkpoints, reproducible digests, external-call models; concolic generational search with trace correlation and assumption counterexamples; `BinaryProgram` adapter.
- Agent: user breakpoint events carry the general-purpose registers (Linux and Windows) for concrete trace import.
- Services: 17 `research.*` commands, exploration worker threads with pause/resume/cancel, research records, `research` settings (solver executable).
- UI: Symbolic Explorer, Path Tree, State & Constraints (constraint inspector), Solver Metrics, Strategy Comparison, Taint Flow, SSA & Dataflow, Concolic; links to disassembly, CFG overlay, provenance; palette commands and activity-bar entry.
- Fixtures `tests/fixtures/research` (branches, loops, aliases, calls, unsupported instruction, hard constraint, taint; ELF and PE).
- Application icon used for the window/taskbar icons, favicon and title bar.

- **First Windows release build**: NSIS installer (per user, no admin rights, English/German, Start menu and desktop shortcuts, `.vether` file association, optional `vether` on the user PATH, WebView2 check, uninstaller) and a portable zip, cross-built from Linux (`tooling/installer/windows/`).
- Bundled Z3 solver for Windows (`solver/z3.exe` front-end over the official `libz3.dll`); used automatically when `z3` is not on PATH.
- `VAST ETHER.exe <file>.vether` opens the project on start.
- GitHub README with banner, badges, architecture and roadmap graphics; social preview image (`docs/assets/`).

### Changed
- Project schema 5 (`research_records`).
- Layout version 5 with the research panels.
- Helper processes (solver, hypervisor and container tools) start without console windows on Windows.
- `THIRD_PARTY_LICENSES.md` in English, with the components redistributed by the installer.

### Fixed
- Black window on Windows: Tauri's `freezePrototype` hardening froze `Object.prototype`, and d3 (used by React Flow) assigns `prototype.constructor`, which then throws during start-up. The option is off; the CSP stays strict.
- Start-up guard (`boot-guard.js`): if the interface cannot render, the window now shows the error, URL and log location instead of staying empty.
- The desktop app writes its log to `%LOCALAPPDATA%\io.vastether.desktop\logs\desktop.log` (release builds have no console), including panics and page loads.

## 0.3.0-alpha.1 — 2026-11-22

Milestone M3: isolation-first dynamic analysis.

### Added
- `ve-runtime-protocol`: trace schema `ve.trace/1` and agent protocol `ve.agent/1`.
- `ve-agent`: in-boundary agent. Linux backend (ptrace: lifecycle, exec/fork/clone, signals, module tracking at `_dl_debug_state`, API-call and coverage breakpoints, rlimits). Windows backend (Debug API, Job Objects, handle-list-restricted inheritance, thread-context breakpoints, mitigation policies, attach/detach, Hyper-V socket listener). ETW kernel-process collector (elevated). Transports: stdio, serial, TCP, Unix socket, AF_HYPERV.
- `ve-runtime`: `RuntimeProvider` / `RuntimeSession` / `SnapshotCapability`, providers Hyper-V, external VM runner (TOML; VirtualBox/QEMU templates), Docker, Podman, bubblewrap, WSL2, local debug (labeled, gated). Isolation policy with probe-verified `network = none`, per-run consent bound to a plan digest, hash-chained audit trail, immutable chunked traces, run manifests, replay requests, run comparison, PDB/analysis/module symbolization with provenance.
- Services: 23 `runtime.*` commands, `runtime.status` event, runtime settings, runs persisted in the project.
- UI: Session Launcher, consent dialog, Isolation Policy editor, Event Timeline (live paging, filters, dropped counters), Processes & Modules with recorded environment, Memory Map, Coverage (with CFG overlay), Trace Inspector (replay, compare, audit).
- Tooling: QEMU disposable-guest builder, runner examples, test image script, runtime fixtures (`tests/fixtures/runtime`, including a PE with a matching PDB).

### Changed
- Project schema 4 (`runtime_runs`, `runtime_trace_chunks`, `runtime_audit`; chunks in `blobs`).
- Default theme recoloured to the VAST ETHER logo palette (violet accent, silver secondary, violet-black surfaces); light theme accent aligned.
- Layout version 4 with the runtime panels.

## 0.2.0-alpha.1 — 2026-11-22

Milestone M2: Windows-first PE pipeline, typed analysis, IR, binary patching.

### Added
- Correlated event envelopes (project/analysis/run/span IDs), JSONL event log.
- Job deadlines (`timed_out`), job journal with recovery (`jobs.interrupted`, `jobs.resume`, `jobs.dismiss`).
- Ingestion pipeline: folders, drag & drop, exclusions, limits, SHA-256 de-duplication, per-asset provenance (`ingest.start`, `ingest.assets`).
- PE security metadata (`binary.pe`, `vether pe`): headers, Rich header, directories, relocations, resources with version info, TLS callbacks, debug directory, unwind info, load config, certificates (presence only), delay imports, CLR, overlay, mitigations (declared / observed / effective with evidence), toolchain hints, anomalies; cross-checked against goblin.
- TLS callbacks as function seeds with provenance `tls_callback`.
- Typed operands and instruction effects (`analysis.instruction`), string extraction (ASCII/UTF-8/UTF-16LE) with xrefs (`analysis.strings`), constants index (`analysis.constants`).
- `ve-ir`: typed IR `ve.ir/1`, validation, evaluator, x86-64 lifter subset, coverage (`analysis.ir`, `analysis.ir_coverage`).
- CFG and call-graph edge provenance and confidence; graph budget (1000 CFG blocks, 400 call-graph nodes, layout in a web worker with timing).
- Binary patching (`ve-patch`, `patch.*`): bytes, x86-64 assembler, NOP, fill, invert branch, strings, integers, PE header fields, append, add section; preview, enable/disable, revert, export with PE checksum.
- UI: PE Headers, Sections, Imports / Exports, Strings, IR, Instruction, Constants, Patches panels; patch dialog; drag & drop overlay; VA/RVA/offset in the status bar; `rva:`/`off:` in go-to; detachable windows; interrupted-job resume.
- Fixtures: DLL with exports, EXE with TLS callbacks and resources, EXE without mitigations, 13 corrupt samples; fuzz targets `pe_meta`, `lift_x86`, `asm_x86`; M2 benchmark example.

### Changed
- Project schema 3 (`assets` since 2, `patches` since 3) with migrations; schema-1/2 files stay verifiable.
- Instructions and blocks in sorted tables, code bitmaps in the engine: analysis 23.9 s → 15.0 s and peak 4.27 GB → 3.18 GB on a 199.5 MB library.
- Product name "VAST ETHER"; documentation in English.

### Fixed
- Dialogs opened from an Enter keydown no longer activate their first button.
- Settings module list now loads when the core connection becomes ready.

## 0.1.0-alpha.1 — 2026-11-22

First alpha of milestone M1: monorepo, Tauri 2 desktop app, CLI `vether`; foundation, module API and host; ELF64/PE32+ loaders, x86-64 decoder; disassembly engine; static analysis (functions, blocks, CFG, call graph, xrefs, runs); `.vether` project format; application services with 39 typed commands; docking UI with overview, disassembly, hex, graphs, explorer, research panels; theme engine (Obsidian, Light); tests, fuzz targets, documentation, ADRs.
