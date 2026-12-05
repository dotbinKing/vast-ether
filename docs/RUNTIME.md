# Dynamic analysis runtime (M3)

VAST ETHER observes programs at runtime **inside an isolation boundary**. The
host never executes a sample. It drives a hypervisor or container engine and
exchanges bytes with an agent (`ve-agent`) that runs inside the boundary. Only
the agent starts the target.

```
 UI (Launcher · Consent · Timeline · Processes · Memory Map · Coverage · Traces · Policy)
   │ runtime.* commands
 ve-services ── RunManager (ve-runtime) ── audit log (hash chain)
                 │ prepare → consent → session → hello → network probe → transfer → launch
                 │                                   → stream → seal → teardown
                 ▼
          RuntimeProvider ──create_session──▶ RuntimeSession ──▶ AgentChannel (bytes)
          ├─ Hyper-V (PowerShell lifecycle, AF_HYPERV socket)
          ├─ External VM runner (TOML: VirtualBox, QEMU, VMware, …)
          ├─ Docker / Podman (Linux ELF)
          ├─ Bubblewrap namespace sandbox (Linux host)
          ├─ WSL2 (Windows host, Linux ELF)
          └─ Local execution — NO isolation, programs you trust
                                                     │ ve.agent/1 (JSON lines)
                                    ┌────────────────▼───────────────┐
                                    │ ve-agent (inside the boundary)  │
                                    │ Windows: Debug API, Job Object, │
                                    │          ETW (elevated)         │
                                    │ Linux:   ptrace, rlimits        │
                                    └─────────────────────────────────┘
```

## Interfaces (`ve-runtime::provider`)

| Interface | Role |
|---|---|
| `RuntimeProvider` | `info()` (kind, isolation level, guest OS, formats), `probe()` (availability with reason), `plan()` (every host command the session will run), `create_session()`, `snapshots()` |
| `RuntimeSession` | `take_channel()` (agent byte stream), `environment()` (image id/digest, snapshot, limits applied), `destroy()` (idempotent, returns a `TeardownReport` with `verified`) |
| `SnapshotCapability` | `list`, `create`, `restore` (Hyper-V checkpoints, runner `restore`/`checkpoint` commands) |
| `ProcessHandle` | a process of a live run (`RunManager::processes`, `inspect`, `stop`) |
| `TraceArtifact` | sealed trace + run manifest (`RunManager::artifact`) |

Isolation levels: `vm` (separate kernel), `container` (namespaces + cgroups), `namespace` (namespaces, agent rlimits), `none` (local debug).

## Safety model

1. **No host execution.** Providers have no placeholder for the sample in any host command; the sample travels over the agent channel and is verified by SHA-256 inside the guest. Tests check every provider plan and that a marker-writing sample leaves no file on the host.
2. **Per-run consent.** `runtime.prepare` returns the plan (provider, isolation, host commands, policy) and a one-time nonce bound to the plan digest. `runtime.start` refuses without `{nonce, accept: true}`; local debug additionally needs `trusted_program: true` and a policy with `allow_host_execution`. Consents expire after 15 minutes.
3. **Network closed by default.** `network = none` is enforced by the provider (`--network none`, no NIC, adapters disconnected, `unshare --net`) **and verified**: before the sample is transferred the agent tries to reach every canary (`1.1.1.1:53`, `8.8.8.8:53`, `9.9.9.9:443` by default). If any is reachable the run ends as `policy_violation` and nothing is started.
4. **Limits in layers.** Provider (VM CPU/RAM, container cgroups, PID limit, read-only root, `cap-drop ALL`, `no-new-privileges`), agent (Job Object memory/process/CPU limits and kill-on-close on Windows; `RLIMIT_AS/CPU/NPROC/CORE/FSIZE` on Linux; wall clock), host (deadline = timeout + 30 s, then stop and teardown).
5. **Fail safe.** If the host disappears, the agent kills the debuggee and exits. If the agent disappears, the run ends as `collector_failed` with a `collector` event marking the gap.
6. **Teardown.** Containers are removed and checked with `ps -a`; VMs are stopped, restored to the clean snapshot and checked with the runner's `status` command.
7. **Audit.** Policy and configuration changes, prepared plans, granted/refused consent, session creation and destruction, launches, stops and outcomes are appended to `runtime/audit.jsonl`. Each entry hashes the previous one; `runtime.audit` reports whether the chain verifies. Per-run entries are stored with the run in the project.

## Isolation policy

| Field | Default | Meaning |
|---|---|---|
| `network` | `none` | `none` (verified) or `allowed` |
| `network_canaries` | 3 public resolvers | targets that must be unreachable |
| `cpus`, `memory_mb` | 1, 1024 | provider and agent limits |
| `timeout_s` | 60 | agent wall clock; host deadline +30 s |
| `cpu_seconds`, `max_processes` | –, 32 | agent limits |
| `max_events` | 200 000 | non-lifecycle events per run; beyond: counted in a `gap` event |
| `max_breakpoints` | 50 000 | coverage breakpoints |
| `max_trace_mb` | 256 | compressed trace budget; beyond: `gap` + `over_budget` |
| `max_output_kb` | 64 | captured stdout/stderr per stream |
| `auto_destroy` | true | tear down when the root process exits |
| `snapshot` | – | snapshot to restore (VM providers) |
| `allow_host_execution` | false | required for local debug |

## Collectors

| Collector | Windows agent | Linux agent |
|---|---|---|
| Process / thread lifecycle | debug events | `PTRACE_O_TRACECLONE/FORK/VFORK/EXEC` |
| Modules | `LOAD_DLL` / `UNLOAD_DLL` (+ CodeView PDB reference) | `/proc/<pid>/maps` diff at the loader's `_dl_debug_state` |
| Exceptions | first/second chance, access-violation data address | fatal signals with `si_addr`, delivered unchanged |
| API calls | software breakpoints on exports; x64 ABI arguments (`rcx, rdx, r8, r9`, stack), typed decoding (`i p s w`) | breakpoints on dynamic symbols; SysV arguments |
| Coverage | one-shot block breakpoints from the static analysis | same |
| Debug strings | `OUTPUT_DEBUG_STRING_EVENT` | n/a |
| Runtime mitigations | `GetProcessMitigationPolicy` (DEP, ASLR, dynamic code, strict handles, extension points, CFG, signature), image relocation | ASLR setting, image relocation, executable stack, `NoNewPrivs`, seccomp, yama |
| Memory map / modules / threads (live) | `VirtualQueryEx`, `EnumProcessModulesEx`, Toolhelp | `/proc` |
| ETW | `Microsoft-Windows-Kernel-Process` (process, thread, image), elevated only; otherwise reported `unavailable` with the reason | n/a |
| System calls | n/a | `PTRACE_SYSCALL` + `TRACESYSGOOD`: entry/exit pairs per thread, ~130 decoded x86-64 calls (arguments by type: path, flags, protection, socket address, signal, buffer preview), result and `errno`, category, heuristic call stack (return addresses into loaded modules found in 512 bytes at `rsp`); `syscall_quiet` calls only counted; `syscall_stats` per process at exit |
| Memory dumps | `VirtualQueryEx` walk at `EXIT_PROCESS_DEBUG_EVENT` | `/proc/<pid>/mem` at `PTRACE_EVENT_EXIT` of the thread-group leader |

Mitigation events are observations. VAST ETHER makes no claim about whether a mitigation can be bypassed.

Known gap: on Linux, while a persistent breakpoint is being stepped over, other threads keep running and can pass that address unobserved. On Windows all threads are suspended during a debug event, so this race does not exist.

Memory dump scopes: `suspicious` (default: writable+executable, or executable and not backed by a file), `executable` (+ the mapped main image), `private` (+ all readable private memory). Budgets `max_region_bytes` (2 MiB) and `max_total_bytes` (16 MiB); truncation is marked. `runtime.dump.import` wraps a dump into a minimal ELF64 / PE32+ at its original address and imports it as a new binary (`memory_dump` provenance).

New collectors are omitted from the wire at their defaults and only requested when the agent's `hello` lists them, so older guest agents keep working.

## Behavior report (`ve.behavior/1`)

`runtime.behavior {run_id}` derives a report from the trace: `behaviors` (id, severity `info|low|medium|high`, title, plain-language explanation, ATT&CK technique where one fits, evidence event `seq`s), `processes` (tree), `files` (operations, bytes written), `network`, `commands`, `memory` (W→X transitions, executable mappings), `dumps`, `registry` (Windows API calls), `syscalls` (counts by name and category, failures) and `limitations`. Rules include discovery, credential access, sandbox and debugger checks, persistence, self-deletion, dropped and executed files, shells, fileless execution (`memfd`), raw sockets, listeners, DNS, connections, write-then-execute memory, process injection (`ptrace`/`process_vm_writev`, Windows remote-thread APIs), privilege changes, process renaming, killing other processes, crashes, modules from temporary paths, unbacked code, long sleeps and mass file changes. A behavior is an observation of this run, not a verdict.

## Libraries (DLL / shared object)

A library cannot start by itself. For a sample whose `image_kind` is `library`, `runtime.prepare` runs it through the agent's **library host** unless `library: false` is given:

```json
"library": { "export": "ve_check_key" | "#3" | null, "call": "auto" | "rundll32" }
```

The agent transfers the sample as `target.dll` / `target.so` and starts *itself* as the traced process (`ve-agent --library-host FILE [--export NAME] [--call auto|rundll32] -- ARGS…`): Windows `LoadLibraryW` (runs `DllMain(DLL_PROCESS_ATTACH)`) + `GetProcAddress` (name or `#ordinal`), Linux `dlopen(RTLD_NOW)` (runs constructors) + `dlsym`. With `auto` up to six arguments are passed — integers (`42`, `0x10`, `-1`) as integers, anything else as a pointer to a NUL-terminated string; `rundll32` passes `(0, module, "args joined", SW_SHOWNORMAL)`. The return value is printed (`ve-library-host: NAME returned …`) and its low byte is the exit code. The library is the *main image* for coverage, breakpoints, mitigations and dumps. The run plan states that initialisation code runs on load. Requires the agent collector `library_host`; older agents are refused with `unsupported_target`.

## Wire formats (`ve-runtime-protocol`)

* **Agent protocol `ve.agent/1`**: JSON lines. Requests `hello`, `put_file`, `file_info`, `network_probe`, `launch`, `attach`, `inspect`, `stop`, `shutdown`. Replies `{"t":"reply","id",…}`, `{"t":"error","id","code","message"}`, events `{"t":"event",…}`. Error codes: `insufficient_privilege`, `not_found`, `invalid_input`, `unsupported`, `busy`, `failed`. File names are confined to the agent work directory.
* **Trace schema `ve.trace/1`**: `{seq, t_ns, kind, …}` with the kinds `process_created`, `process_exited`, `module_loaded`, `module_unloaded`, `thread_created`, `thread_exited`, `exception`, `breakpoint`, `api_call`, `coverage`, `debug_string`, `mitigation`, `output`, `collector`, `gap`, `etw`, `syscall`, `syscall_stats`, `memory_dump`, `summary`. `t_ns` is guest-monotonic time since launch. `seq` is gap-free; dropped events are counted in `gap` and `summary` events.

## Traces

Traces are recorded in chunks of 4 096 events (zlib-compressed JSON lines), addressed by SHA-256 and indexed by sequence range, time range and per-kind counts. Chunks are written to disk while recording. A sealed trace is immutable: its digest covers the index and every chunk, and loading verifies both. The UI pages events with a cursor. The live view keeps a bounded ring of 20 000 events (the browser keeps 50 000). Anything outside that window is reported as `dropped_from_view` and remains complete in the trace.

## Run manifest (`ve.run/1`)

Each run records what is needed to judge whether two runs are comparable and to repeat one:

* **Sample:** name, SHA-256, size, format, static base, binary id, analysis run id.
* **Provider and session:** provider id, isolation level, image id and digest, snapshot name and id, limits applied, provider version.
* **Guest:** OS build, architecture, hostname, user, elevation, agent version and protocol.
* **Host:** OS, architecture, core version.
* **Inputs:** arguments, the complete environment (nothing is inherited; `VE_RUN_SEED` is set), stdin and input files (SHA-256 each), seed.
* **Policy:** the policy and its digest, consent record, network probe results.
* **Clocks:** host prepared/started/ended, guest wall clock at handshake, definition of the event clock.
* **Instrumentation:** collectors requested and their availability and state.
* **Loaded libraries:** with SHA-256 and PDB reference.
* **Result:** status, exit code or signal, duration, events, dropped events, collector overhead, breakpoints, coverage hits, typed error reason.
* **Teardown and trace:** teardown report, trace digest.

**Replay** (`runtime.replay`) prepares a new run from a manifest. It uses the same sample bytes, arguments, environment, inputs, seed, policy, provider and snapshot, links the new run with `replay_of`, and needs a new consent. Replay repeats the inputs; it does not guarantee bit-exact execution.

**Compare** (`runtime.compare`) reports environment differences. A run is `comparable` only if no material field differs: sample, provider, image, snapshot, OS build, policy, arguments, environment, inputs and seed. It also compares modules (added, removed, changed hash), coverage (both / only A / only B), API call counts, exceptions, event counts and the outcome.

## Symbols

`runtime.symbolize` resolves addresses with explicit provenance, in this order:

1. `pdb`: a local PDB whose GUID and age match the module's CodeView record. It is looked up in symbol-store layout (`<dir>/<name>/<GUID><age>/<name>`) or flat in `pdb_dirs`. Symbol servers are never contacted. A PDB with a different GUID or age is reported as `mismatch` and not used.
2. `analysis`: function names from the static analysis of the main image.
3. `module`: `module+offset`.

Inside the guest, the agent symbolizes exception addresses and API call return addresses from export tables (`module!export+off`).

## Typed errors

Runtime errors carry `context.runtime`:

| Reason | Meaning |
|---|---|
| `provider_unavailable` | Provider missing or not ready. |
| `vm_not_found` | The configured VM does not exist. |
| `insufficient_privilege` | The OS or hypervisor denied access (attach, Hyper-V group, ETW). |
| `consent_required` | No valid consent for this run. |
| `policy_violation` | Isolation could not be verified. |
| `host_execution_denied` | Local debug was requested without permission. |
| `agent_unreachable` | The agent channel could not be opened or was lost. |
| `agent_failed` | The agent returned an error. |
| `collector_failed` | The agent stopped before the run finished. |
| `unsupported_target` | The provider cannot run this binary format. |

## Run status

| Status | Meaning |
|---|---|
| `prepared` | The run is prepared and waiting for consent. |
| `starting` | The session is being created. |
| `running` | The target is running. |
| `completed` | The target exited normally. |
| `crashed` | The target died from an unhandled exception or fatal signal. |
| `stopped` | The run was stopped by the user. |
| `timed_out` | The run hit its time limit. |
| `cancelled` | The run was cancelled. |
| `policy_violation` | Isolation could not be verified; the sample was never started. |
| `collector_failed` | The agent was lost before the run finished. |
| `failed` | The run could not be set up. |

A terminal status is published only after the trace is sealed and, if configured, the session is torn down.

## Setting up providers

Configuration lives in `settings.json` under `runtime` (`runtime.config.get` / `runtime.config.set`). Runner TOML files are read from `<config>/runtime/vm-runners/` and from `runner_dirs`.

* **Docker / Podman:** set `docker_image` / `podman_image` to a local image with the glibc runtime your samples need. Images are never pulled. `tooling/runtime/make-test-image.sh` builds the minimal test image `vast-ether/runtime-test:1`. The Linux agent binary is bind-mounted read-only.
* **QEMU (disposable Linux VM):** run `tooling/runtime/build-qemu-guest.sh <vmlinuz> <ve-agent> <out>`, then copy `tooling/runtime/vm-runners/qemu-linux.toml` into the runner directory and set `kernel`, `initrd`, `image_id` and `accel`. Each run boots a pristine initramfs with no disk and no NIC. The agent is reached over the guest's second serial port, which the host sees as a Unix socket.
* **VirtualBox (Windows guest):** see `tooling/runtime/vm-runners/virtualbox-windows.toml.example`. Install `ve-agent.exe --listen-tcp …` in the guest, take a `clean` snapshot, and reach the agent over a channel-only internal NIC or port forward. The analysis NIC is detached under `network = none`.
* **Hyper-V:** add `{ "vm": "...", "snapshot": "clean" }` to `runtime.hyperv`. The guest runs `ve-agent.exe --listen-hvsock <service-id>` at boot (default id in `hyperv::DEFAULT_SERVICE_ID`). On the host, register the service id once under `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Virtualization\GuestCommunicationServices\<id>`. The user must be in *Hyper-V Administrators*.
* **WSL2:** set `wsl_distro`. The Linux agent runs as root inside `unshare --pid --fork --net`. WSL shares one VM between distributions and mounts the host drives, so its isolation is weak and it is labeled that way.
* **Local execution** (`local-debug`): always listed. The launcher enables host execution for it, and the consent dialog warns that the program runs on this computer without isolation and with network access; the run starts only after both checkboxes are confirmed. The network canary cannot be enforced on the host, so a reachable canary is recorded as an accepted warning on the run (and in the audit trail) instead of blocking it. All isolated providers still fail closed.

## Limitations (M3)

* x86-64 targets only. On Windows, only the debugged process itself is followed (`DEBUG_ONLY_THIS_PROCESS`); child processes are recorded as ETW events when ETW is available.
* ETW decodes header fields only (provider, event id, pid, tid, timestamp), not payloads.
* No sampling profiler; coverage is breakpoint-based (one-shot), bounded by `max_breakpoints`.
* The Windows agent, Hyper-V provider and ETW collector are compile-checked and clippy-clean for `x86_64-pc-windows-gnu`, but were not executed in the development environment (no Windows host or VM available there).
* Replay repeats inputs. It is not record-and-replay of the execution.
* System-call tracing is Linux only; Windows runs rely on API-call hooks (the default list covers ~55 APIs). Call stacks are heuristic (stack scan, no unwinding).
* The library host runs the agent's own start-up code in the traced process before the library loads; those events are part of the trace. The Windows library host is compile-checked but was not executed in the development environment.
