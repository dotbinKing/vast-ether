# API — IPC commands (contract 0.3)

Call: `ve_invoke(command, payload)` (Tauri) or `POST /invoke {command, payload}` with a bearer token (development bridge, 127.0.0.1 only). Response: JSON. Errors: `VeError {code, message, context?}` with `code` one of `invalid_input`, `unsupported`, `limit_exceeded`, `cancelled`, `timeout`, `not_found`, `permission_denied`, `contract_violation`, `integrity_failure`, `version_mismatch`, `io`, `invalid_state`, `internal`. Unknown commands and unknown payload fields are rejected.

Addresses (`VirtualAddress`, `Rva`, `FileOffset`) and 64-bit values are hex strings (`"0x140001000"`).

The command list is a closed enum (`CommandName`, 80 commands) mirrored in `packages/module-sdk/src/contract.ts`; a Rust test keeps both in sync. The same commands are available through the CLI.

## Core, modules, settings

| Command | Payload → result |
|---|---|
| `core.info` | → version, module API, platform, offline/telemetry flags, command list |
| `modules.list` | → modules with manifest, state, granted/denied permissions |
| `modules.set_enabled` | `{id, enabled}` |
| `settings.get` / `settings.set` | `{patch}` validated partial update (`theme`, `theme_effects`, `linear_sweep`, `embed_binaries`, `ui_scale`, `analysis_timeout_s`, …) |
| `themes.list` / `themes.install` / `themes.remove` | `{path}` / `{id}` |
| `workspace.get_state` / `workspace.save_state` | `{key}` / `{key, value}` (≤ 2 MiB) |
| `events.poll` | → `{events: EventEnvelope[], dropped, jobs}` |

### Events

`EventEnvelope {schema_version: 1, seq, timestamp, project_id?, analysis_id?, run_id?, span_id, parent_span_id?, plugin_id?, event}` where `event.type` is one of `project.opened`, `project.saved`, `binary.imported`, `analysis.started`, `analysis.progress`, `analysis.completed`, `analysis.cancelled`, `analysis.failed`, `analysis.timed_out`, `ingest.started`, `ingest.progress`, `ingest.completed`, `job.interrupted`, `module.state_changed`, `function.selected`, `graph.node.selected`, `reference.navigate`, `workspace.layout.changed`.

## Projects

| Command | Payload → result |
|---|---|
| `project.new` | `{name?}` |
| `project.open` | `{path}` → summary, `warnings` (verifies integrity, migrates schema 1/2 in memory, replays patches) |
| `project.save` | `{path?, embed_binaries?}` → `{path, verify, embedded}` (atomic, verified after writing) |
| `project.close` / `project.summary` | |
| `project.rename` | `{name}` → summary (trimmed, control characters removed, ≤ 120 characters; marks the project dirty). `project.save` to a new path adopts the file name when the project still has the default name or the previous file's name |
| `project.links` | `{}` → `{links: [{binary_id, import, library, slot, target_binary_id, target_name, address, forwarder}], dependencies: [{binary_id, library, imports, target_binary_id?}]}` — imports resolved to exports of libraries in the project (PE by library file name, ELF by unique export name) |
| `project.recent.remove` | `{path}` — remove an entry from the recent-projects list (the file is untouched) |
| `project.delete` | `{path, to_trash = true}` — delete a `.vether` file (verified SQLite header; never the open project) and its `-wal`/`-shm`/`-journal` files; recycle bin by default; removes it from the recent list |
| `research.annotations` / `research.upsert` / `research.delete` / `research.rename_function` / `research.history` | notes, labels, comments, bookmarks, highlights, history. A `highlight` annotation marks a byte range: `target.id = "hl:<file offset>:<length>"`, `target.address` = VA of the first byte when mapped, `color` = CSS colour |

## Ingestion and jobs

| Command | Payload → result |
|---|---|
| `binary.import` | `{path, analyze = true}` → `{binary, duplicate, job_id}` (single file, provenance `file_chooser`) |
| `ingest.start` | `{paths[], exclude?, max_depth?, max_files?, max_file_size?, analyze?, discovered_via?}` → `{job_id}`; `discovered_via` ∈ `file_chooser`, `drag_drop`, `directory_scan`, `cli` |
| `ingest.assets` | `{status?, job_id?}` → `{assets: AssetRecord[], summary?}` |
| `analysis.start` | `{binary_id, linear_sweep?, user_functions?, timeout_ms?}` → `{job_id}` (`timeout_ms = 0`: no deadline) |
| `analysis.status` / `analysis.jobs` / `analysis.cancel` | `{job_id}`; status ∈ `running`, `completed`, `cancelled`, `failed`, `timed_out` |
| `jobs.interrupted` | → journal entries of jobs that did not finish before the last shutdown |
| `jobs.resume` | `{journal_id}` → `{jobs}` (re-verifies input SHA-256; changed inputs → `integrity_failure`) |
| `jobs.dismiss` | `{journal_id}` |

## Binaries

| Command | Payload → result |
|---|---|
| `binary.list` | → binary summaries (`patches`, `analysis_stale` included) |
| `binary.remove` | `{binary_id}` — remove a binary and its annotations, assets and research records from the project (cancels its running job) |
| `binary.info` | `{binary_id}` → full loader model of the working copy |
| `binary.read` | `{binary_id, offset, length ≤ 256 KiB}` → bytes of the working copy |
| `binary.relink` | `{binary_id, path}` (hash must match the original) |
| `binary.pe` | `{binary_id}` → `PeMetadata` (PE only; `unsupported` otherwise) |

`PeMetadata` (version 1): `dos`, `rich`, `coff`, `optional` (incl. `computed_checksum`), `data_directories` (with section, file offset, `in_bounds`), `sections` (perms, flags, entropy), `relocations`, `resources` (entries, `version_info`, `manifest`), `tls` (callbacks), `debug` (CodeView, POGO, REPRO, EX_DLLCHARACTERISTICS), `exceptions` (unwind summary + entries), `load_config`, `certificates` (`verified` is always false), `delay_imports`, `export_directory`, `clr`, `overlay`, `mitigations[] {id, name, declared, observed, effective, evidence[], confidence}` (`yes`/`no`/`unknown`/`not_applicable`), `toolchain[] {category, claim, evidence[], confidence}`, `anomalies[]`, `diagnostics[]`.

## Analysis views

| Command | Payload → result |
|---|---|
| `analysis.functions` | `{binary_id, filter?, offset?, limit?, sort?}` → `{total, items}` (each with `provenance`) |
| `analysis.function` | `{binary_id, entry}` → summary, callees, callers |
| `analysis.listing` | `{binary_id, section, first, count ≤ 2000}` |
| `analysis.resolve` | `{binary_id, target}` → VA, section, row, function, kind |
| `analysis.cfg` | `{binary_id, entry, max_lines?, max_blocks? = 1000}` → `GraphView` (`truncated`, edges with `provenance`, `confidence`) |
| `analysis.callgraph` | `{binary_id, focus?, hops?, max_nodes?}` → `GraphView` |
| `analysis.xrefs` | `{binary_id, address}` → refs to / from |
| `analysis.search` / `analysis.problems` | |
| `analysis.instruction` | `{binary_id, address}` → `{address, rva, file_offset, detail: InsnDetail, ir, function, block, targets[], refs_from, refs_to}` |
| `analysis.strings` | `{binary_id, offset?, limit? ≤ 5000, query?, encoding?, min_length?, referenced_only?, address?}` → `{total, matched, truncated, strings[] {va, offset, section, encoding, length, byte_len, terminated, text, xrefs}}` |
| `analysis.constants` | `{binary_id, value?, min?, max?, mode? = uses / distinct, offset?, limit?}` → uses with instruction, function, text, `is_address`; or distinct values with counts |
| `analysis.ir` | `{binary_id, entry}` → `IrFunction` (`version: "ve.ir/1"`, blocks, instructions with `stmts` and rendered `lines`, coverage); invalid IR is never returned |
| `analysis.explain_function` | `{binary_id, entry}` → `{name, headline, purpose[{label, confidence, reasons[]}], text[], categories[{category, verb, apis[]}], calls[], strings[], constants[{value, meaning, at}], risky[{api, why}], hints[], stats{instructions, blocks, loops, callers, pointer_refs, calls, recursive, leaf, xor, shift, mul, …}}` — plain-language, evidence-based summary built from static facts |
| `analysis.interesting` | `{binary_id, limit? = 12}` → `{functions[{entry, name, score, reasons[], categories[], instructions, blocks}], total}` — functions worth reading first (main, network/process/crypto/loader APIs, risky calls, strings, pure computation) |
| `analysis.ir_coverage` | `{binary_id, limit? = 2 000 000}` → lifted / partial / unsupported counts, unsupported mnemonics |
| `analysis.decompile` | `{binary_id, address}` (entry or any address inside the function) → `Decompiled` (`version: "ve.decompile/1"`): `signature`, `lines[{indent, tokens[{kind, text, target?, var?}], va?}]`, `variables[{index, key, name, type, kind, location}]`, `text` (aligned `// 0x…` address comments), `addr_map[[va, line]]`, `warnings`. Function labels and saved variable names are applied |
| `insight.goals` / `insight.analyze` | `{}` → goals; `{binary_id, goal?, limit?}` → `{goal, summary, functions[], strings[], facts[], total_candidates}` |
| `obfuscation.scan` | `{binary_id, refresh?}` → `ve.obfuscation/1` report: `{score 0–100, level none/low/moderate/heavy, techniques[{id, name, count, severity}], detections[{id, technique, severity, confidence possible/likely/certain, address, function?, function_name?, title, detail, evidence[], resolution{status resolved/partial/hint, summary, values[{address, kind, text, detail?}], patches[{address, description, request}], edges[[from, to]]}}], truncated, stats, catalog[]}`. Cached per analysis run and patch state; refused while the module `ve.analysis.obfuscation` is switched off. `patches[].request` is a `patch.preview` / `patch.apply` request |
| `obfuscation.apply` | `{binary_id, ids?}` → `{added, skipped}` — adds the recovered values of the given detections (all when empty) as `deobf: …` comments |
| `capabilities.scan` | `{binary_id, refresh?}` → `ve.capabilities/1`: `{capabilities[{id, name, namespace, scope, attack[], mbc[], description, source, matches[{function?, name?, evidence[]}]}], attack[{technique, capabilities[]}], mbc[], namespaces{}, rules, rule_errors[], functions}`; user rules from `<config>/rules/*.toml` |
| `diff.binaries` | `{a, b}` (binary ids) → `ve.diff/1`: `{summary{functions_a, functions_b, matched, identical, changed, added, removed, similarity, truncated}, pairs[{status, a?, b?, similarity, method}]}` |
| `diff.function` | `{a: {binary_id, entry}, b: {binary_id, entry}}` → `{rows[{op same/changed/added/removed, a?{va, text}, b?{va, text}}], differences}` |
| `runtime.unpack` | `{run_id}` → `ve.unpack/1`: `{unpacked, summary, regions[{seq, pid, address, size, prot, verdict, score, entropy, code_ratio, headers[{offset, kind, layout}], executed[], transitions[], entry_guess?, evidence[]}], dumps, protection_changes}` |
| `runtime.unpack_import` | `{run_id, seq, offset?, analyze?}` → import result; with `offset` an embedded PE/ELF is carved (mapped PE images converted to file layout) |
| `export.save_text` | `{path, content}` → `{path, bytes}` — saves text a plugin or panel produced to an absolute path the user chose |
| `analysis.decompile_rename` | `{binary_id, entry, key, name}` — rename a pseudocode variable (`key` from `variables`); empty `name` restores the generated one. Stored as a project label |

`InsnDetail`: `va, len, bytes, mnemonic, operands_text, operands[] (register | immediate | memory | branch, with size and access), flow, class, target, prefixes, regs_read, regs_written, flags_read, flags_written, stack_delta, cpu_features, backend`.

## Patching

| Command | Payload → result |
|---|---|
| `patch.preview` | `{binary_id, request}` → `Compiled {kind, description, va, ops, changes[], warnings[], listing_before[], listing_after[]}` (no side effects) |
| `patch.apply` | `{binary_id, request}` → `{patch: PatchRecord, compiled, binary}` |
| `patch.list` | `{binary_id}` → `{patches, summary {patches, enabled, analysis_stale, original_sha256, working_sha256, …}}` |
| `patch.revert` | `{binary_id, patch_id}` (refused if a later patch depends on it) |
| `patch.set_enabled` | `{binary_id, patch_id, enabled}` |
| `patch.export` | `{binary_id, path, overwrite?, update_checksum?}` → `{path, report {size, sha256, original_sha256, patches, changed_bytes, appended_bytes, checksum}}` |
| `patch.fields` | `{binary_id}` → editable PE header fields with current values and flag names |

`request` kinds: `bytes`, `assemble`, `fill`, `nop`, `invert_branch`, `string`, `integer`, `pe_field`, `append`, `add_section` — see [PATCHING.md](PATCHING.md).

## Dynamic analysis (`runtime.*`)

Nothing executes without `runtime.prepare` → `runtime.start` with the returned consent nonce. Errors carry `context.runtime` (see [RUNTIME.md](RUNTIME.md#typed-errors)).

| Command | Payload → result |
|---|---|
| `runtime.providers` | `{format?, network?}` → `{providers: [{info, status, backend, outer, inner}], ranking?: [{provider, score, recommended, reasons, layers}], preferred?}` (kind, isolation, guest OS, formats, availability with reason; `ranking` when `format` is given, strongest first) |
| `runtime.backends` | `{}` → `{host_os, backends: [{id (`windows-sandbox`, `hyperv`, `qemu`, `virtualbox`, `vmware`, `docker`, `podman`, `bubblewrap`, `wsl2`), label, family, summary, hosts, guests, hosts_inner, as_inner, homepage, enabled, detection: {host_supported, installed, ready, program, version, note, distributions}, configured, providers, inner_in, install?: {backend, summary, steps: [{purpose, program, args}], elevation, restart, license, homepage}, job?}], stacks, combinations: [{id, label}]}` |
| `runtime.backend.install` | `{backend, confirm: true}` → `{started, backend}`; checks that the plan's programs exist (winget, wsl.exe, …), then runs the shown official installation in the background (audited). Progress in `runtime.backends` `job: {state: running\|done\|failed\|cancelled, started, finished?, exit_code, log, plan, phase, progress (0..1 or null), steps: [{purpose, state: pending\|running\|done\|failed\|skipped}], hint?, restart_required}`; exit code 3010 counts as success with restart. The plan has `download` (approximate size) |
| `runtime.backend.cancel` | `{backend}` → `{cancelled}`; stops the installer process VAST ETHER started (audited) |
| `runtime.host.check` | `{}` → `{os, system, admin, status: ok\|warn\|fail, checks: [{id, label, status: ok\|warn\|fail\|unknown, detail, fix}], checked_at}`: Windows edition, hardware virtualization, administrator rights, winget, WSL, free disk space, memory (Linux: KVM, rights, disk). Read-only |
| `runtime.config.get` / `runtime.config.set` | runtime settings (agents, images, runner dirs, backend switches, Hyper-V/QEMU/VirtualBox/VMware VMs, combinations, PDB dirs, default policy); set is audited and re-registers providers |
| `runtime.policy.get` / `runtime.policy.set` | `{policy}`; set validates and is audited |
| `runtime.prepare` | `{binary_id, provider, args?, env?, stdin_b64?\|stdin_text?, inputs?: [{name, data_b64}], policy?, collectors?: {coverage, api_calls?, etw, breakpoints?, hash_modules?, syscalls?, memory_dumps?: false \| {scope, max_region_bytes?, max_total_bytes?}}, seed?, library?: false \| {export?, call?: auto\|rundll32}}` → `{plan: {run_id, provider, sample, host_commands, policy, policy_digest, warnings}, consent: {nonce, plan_digest, statement, requires_trusted_ack, expires_in_s}}` |
| `runtime.start` | `{run_id, consent: {nonce, accept, trusted_program?}}` → run summary |
| `runtime.discard` | `{run_id}` drops a prepared run |
| `runtime.runs` | `{}` → `{runs: [RunSummary]}` |
| `runtime.status` | `{run_id}` → summary, result, network probe, session environment, processes, teardown, collectors, guest, policy |
| `runtime.manifest` | `{run_id}` → run manifest `ve.run/1` |
| `runtime.behavior` | `{run_id}` → behavior report `ve.behavior/1` (see [RUNTIME.md](RUNTIME.md#behavior-report-vebehavior1)) |
| `runtime.dump.import` | `{run_id, seq, analyze = true}` → import the `memory_dump` event as a new binary |
| `runtime.events` | `{run_id, after?, limit?, kinds?, pid?, text?, categories?}` → `{events, next_after, more, dropped_from_view, source: live\|trace, status, last_seq}` |
| `runtime.inspect` | `{run_id, what: modules\|threads\|memory_map}` → live items (running sessions only) |
| `runtime.stop` / `runtime.cancel` | `{run_id}` → summary |
| `runtime.destroy` | `{run_id}` → `{destroyed, verified, steps, errors}` |
| `runtime.coverage` | `{run_id}` → covered blocks mapped onto the analysis (`functions[{entry, name, blocks, covered, covered_blocks}]`, totals) |
| `runtime.compare` | `{a, b}` → comparison (environment, modules, coverage, API calls, exceptions, events, outcome, `comparable`, `same_behaviour`) |
| `runtime.replay` | `{run_id}` → a new prepared run with identical inputs (`replay_of`) |
| `runtime.audit` | `{run_id?}` → `{entries, chain_verified}` |
| `runtime.symbolize` | `{run_id, addresses}` → `{symbols: [{module, offset, symbol, displacement, provenance}], pdb: [status]}` |
| `runtime.snapshots` / `runtime.snapshot.create` | `{provider, name?}` → snapshots of providers with `SnapshotCapability` |

Event: `runtime.status {run_id, status}` on every status change.

Runtime addresses in events and manifests are plain JSON numbers (user-space x86-64 addresses fit in 47 bits); raw argument values are hex strings.

## Research (`research.*`, M4)

Static/symbolic only: nothing is executed. Functions are given as a name or `0x…` address. Integers above 2⁵³ in responses (models, addresses) are `0x…` strings. Results of `taint`, `compare`, `concolic`, finished explorations and checkpoints are stored as research records and saved with the project.

| Command | Request → response |
|---|---|
| `research.solver` | `{solver_program?, solver_args?}` (sets and persists when given) → `{backend, version, available, solver_program, solver_args, logic, engine}` |
| `research.assumptions.validate` | `{assumptions: [{id, text, provenance?}]}` → `{assumptions: [{id, valid, result, parsed, smt, message}]}` (each checked against the earlier valid ones) |
| `research.dataflow` | `{binary_id, function}` → `{entry, abi, blocks: [{index, start, end, succs, preds, exit, idom, frontier, reachable, live_in, live_out, reaching_in}], unresolved, calls, ssa_text, live_in_registers, stack, summary, precision}` |
| `research.taint` | `{binary_id, function, config: {sources: [{kind: register, name} \| {kind: call_return, callee}], sinks: [{kind: call_arg, callee, arg} \| {kind: store_address} \| {kind: indirect_target} \| {kind: return}], sanitizers, through_memory?, through_address?, through_unknown_calls?}, run_id?}` → `{record_id, entry, report: {flows: [{sources, sink, sink_va, path, precision, evidence}], sanitized, tainted_instructions, alias_analysis, assumptions}, dynamic: [{sink_va, run_id, label: evidence\|hypothesis, event_seq?, in_function?, note}]}` |
| `research.explore.start` | `{binary_id, function, targets?, avoid?, config?: ExploreConfig}` → exploration status (runs on a worker thread) |
| `research.explore.list` | `{}` → `{explorations: [status]}` |
| `research.explore.status` / `.pause` / `.resume` / `.cancel` | `{id}` → `{id, binary_id, function, running, outcome, stats, solver, queued, covered, findings, states, wall_ms, strategy}` |
| `research.explore.report` | `{id, max_states?}` → `ExploreReport` (`engine, config, outcome, stats, solver, solver_backend, coverage, states, findings, pruned, completeness_boundaries, complete, assumptions, approximations, queued, wall_ms, digest`) |
| `research.explore.state` | `{id, state}` → `{record, available, prune: {code, text, limits_completeness}?, detail: {registers, constraints: [{origin, text, smt}], writes, write_count, call_stack, approximations, trace, smt}?}` |
| `research.explore.checkpoint` | `{id}` (paused) → `{record_id, steps}` |
| `research.explore.restore` | `{record_id, start?}` → status of a new exploration continuing the checkpoint |
| `research.compare` | `{binary_id, function, targets?, avoid?, config?, strategies?}` → `{record_id, function, budgets, seed, rows: [{strategy, outcome, steps, instructions, states, forks, merges, completed_paths, solver_calls, solver_queries, cache_hits, unknown, timeout, coverage, findings, pruned, complete, wall_ms, digest}]}` |
| `research.concolic` | `{binary_id, function, targets?, avoid?, config?, inputs?: {reg: number\|"0x…"}, max_runs?, run_id?, breakpoint_id?}` → `{record_id, seed, imported_registers, run_id, report: {runs, coverage, unsat_flips, unknown_flips, assumptions: [{id, text, counterexample}], correlation: {source, matched, trace_len, divergence, divergence_va, label}, solver_queries}}` |
| `research.records` | `{record_id?, kind?}` → `{records: [summary]}` or one record with `body` |

`ExploreConfig`: `{strategy: dfs|bfs|coverage|random, seed, budgets: {max_states, max_steps, max_instructions, max_solver_calls, max_wall_ms, solver_timeout_ms, max_depth, loop_bound, max_call_depth, max_expr_size}, assumptions: [{id, text, provenance}], inline_calls, call_models: {name|0x…: {kind: havoc|return_const|terminate, value?}}, subsumption, merge, keep_on_unknown}` (unknown fields are rejected). State statuses: `queued`, `forked`, `returned`, `target`, `terminated`, `unsupported`, `pruned` + `reason` (see [RESEARCH.md](RESEARCH.md#43-path-explosion)).

## Vulnerability research (`vuln.*`, M5)

See [VULN.md](VULN.md). Findings use `ve.finding/1`, campaigns `ve.validation/1`, matrices `ve.mitigations/1`, reports `ve.vuln-report/1`. Every finding has `exploitability: "not_assessed"`.

| Command | Params → result |
|---|---|
| `vuln.detectors` | `{}` → `{detectors: [{id, classes, description}], adapters: [{id, description}]}` |
| `vuln.scan` | `{binary_id, detectors?: [id]}` → `{added: [id], updated: [id], stats: {functions_scanned, functions_skipped, functions_failed, drafts}, duration_ms}` (needs an analysed binary; merges by fingerprint; attaches relevant mitigations) |
| `vuln.findings` | `{binary_id?, status?}` → `{findings: [{id, class, title, cwe, severity, status, binary, location, confidence, detectors, evidence_count, evidence_kinds, reproductions, updated_at}], exploitability, statement}` |
| `vuln.finding.get` | `{id}` → `{finding, campaigns}` |
| `vuln.finding.update` | `{id, status?, severity?, notes?, evidence?}` → summary (`evidence` adds a `manual` item) |
| `vuln.triage` | `{run_id}` → `{observation: {outcome, signature, reports, exit_code, signal, static_pc, fault_address, event_seq, summary, stderr_tail, stdout_head}, added, updated, correlated: [[id, id]]}` |
| `vuln.mitigations` | `{binary_id}` → `{schema, binary, format, rows: [{id, name, state, source, evidence, caveat}], gaps, runs, caveat}` |
| `vuln.cwe` | `{}` → `{cwe: [{id, name, description, findings}]}` |
| `vuln.validate.prepare` | `{finding_id, provider, patched_binary_id?, budget?: {max_attempts, max_minimize_attempts, max_seconds, run_timeout_s, max_input_bytes}, args?}` → `{campaign, consent: {nonce, statement, expires_in_s}}`. Refuses providers without isolation and builds whose hash changed. |
| `vuln.validate.start` | `{campaign_id, consent: {nonce, accept}}` → `{campaign_id, status}` (runs on a worker thread) |
| `vuln.validate.status` | `{campaign_id}` → campaign (`status`, `phase`, `verdict`, `hypotheses`, `attempts`, `minimized`, `fix`, `log`, `stop_reason`, `elapsed_s`) |
| `vuln.validate.cancel` | `{campaign_id}` → `{campaign_id, status}` |
| `vuln.campaigns` | `{finding_id?}` → `{campaigns: [summary]}` |
| `vuln.report` | `{format: json\|markdown\|html, finding_ids?, binary_id?, path?}` → `{format, mime, filename, content, findings, path}` (`path`: also written atomically) |

## Knowledge base and state DB (`kb.*`, `state.*`, M6)

See [KNOWLEDGE.md](KNOWLEDGE.md). Nodes: `{id, kind, label, props, created_at}`. Edges: `{id, src, dst, kind, origin, tool, tool_version, confidence, scope, evidence, props, created_at, other?: [label, kind]}`. Origins: `static`, `dynamic`, `derived`, `manual`. The graph is shared across projects (`config_dir/knowledge.db`, `config_dir/states.db`).

| Command | Params → result |
|---|---|
| `kb.ingest` | `{}` → `{added, parts: [{part, report: {ingest_id, unchanged, nodes_added, edges_added, claims_added, artifacts_added, nodes_seen, edges_seen}}]}` — ingests the open project (analysis, versions, links, runs, research, findings); unchanged parts add nothing |
| `kb.stats` | `{}` → `{graph: {schema_version, nodes, edges, claims, artifacts, ingests, fingerprints, node_kinds, edge_origins, bytes}, states, recent_ingests: [ingest]}` |
| `kb.search` | `{text, kinds?: [kind], origin?, scope?, limit?, offset?}` → `{nodes, total}` |
| `kb.node` | `{id}` → `{node, claims, conflicts: [key], edge_counts, timeline: [ingest]}` |
| `kb.edges` | `{id, direction?: out\|in\|both, kinds?, limit?, offset?}` → `{edges, total}`; with `edge: <edge id>` → `{edge, src, dst, artifacts: [{sha256, kind, size}]}` (the "why") |
| `kb.neighbors` | `{id, depth? ≤ 6, edge_kinds?, node_kinds?, max_nodes?}` → `{nodes, edges, truncated}` |
| `kb.function` | `{id: fn:…}` → `{function, blocks: <count>, flow, calls, observed, taint, findings: [{finding, evidence, validated_by}], similar}` |
| `kb.matches` | `{id: fn:…}` → `{matches: [{node, binary, same_binary, same_name, evidence: [fingerprint kind], similarity, note}]}` |
| `kb.libraries` | `{}` → `{candidates: [{fingerprint, binaries, nodes, names}]}` |
| `kb.queries` | `{action: list\|save\|delete, name?, query?}` → `{queries: [{name, query}]}` |
| `kb.retention` | `{action: forget, scope}` → `{scope, nodes_removed, edges_removed, artifacts_removed}`; `{action: prune, days}` → `{runs_removed, nodes_removed, artifacts_removed}` |
| `kb.export` | `{scope?, path?}` → `{header, bytes, path, content}` (`ve.graph/1` JSON lines; `content` is null when written to `path`) |
| `kb.import` | `{path\|content}` → ingest report; rejected without writing on schema, checksum or reference errors |
| `state.groups` | `{}` → `{groups: [{group_id, kind, source, env, states, deltas, bytes, pinned, created_at}]}`; `{group}` → `{states: [{id, local, parent, depth, storage, size, checksum}]}` |
| `state.get` | `{id}` → `{record (incl. predicates, meta, checksum), values, verified: true}` (restored through the snapshot/delta chain; every step checksummed) |
| `state.diff` | `{a, b}` → `{a, b (records), changed: [{key, a, b}], unchanged, related, predicates_added, predicates_removed}` |
| `state.maintain` | `{action: gc}` → `{verified, failed, orphans_removed, empty_groups_removed}`; `{action: quota, max_bytes}` → `{removed_groups, bytes, max_bytes}`; `{action: pin, group, pinned}`; `{action: delete, group}` |

## Experiments, datasets, remotes and exchanges (M7)

See [EXPERIMENTS.md](EXPERIMENTS.md). Definitions follow `ve.experiment/1`; workers speak `ve.worker/1`; bundles are `ve.experiment-bundle/1`.

| Command | Params → result |
|---|---|
| `dataset.list` | `{}` → `{datasets: [{id, name, version, items, provenance}], builtin: [{name, version, items, description, provenance, manifest}]}` |
| `dataset.load` | `{name}` (built-in manifest) → `{id, name, items}` — hashes computed and checked against the manifest |
| `dataset.import` | `{dir, name?, version?, license?, source?, url?, upstream_version?, note?, label_from_name? = true}` → `{id, name, items, labelled, provenance}` (ELF/PE files, ≤ 256 MiB each, ≤ 5000 files) |
| `dataset.get` | `{id}` → `Dataset` |
| `experiment.template` | `{kind: analyze\|strategies\|detectors\|differential\|decompile, dataset_id}` → `ExperimentDefinition` skeleton |
| `experiment.create` | `{definition}` → `{id, runs}` (validated, immutable, content-addressed id) |
| `experiment.list` | `{}` → `{experiments: [...], workers: [{id, label, isolated, remote?, detail}]}` |
| `experiment.get` | `{id}` → `{definition, runs_planned, executions, iterations}` |
| `experiment.start` | `{experiment_id, worker? = auto\|process\|in_process\|<remote id>}` → `{execution_id}` (background; `experiment.progress` events) |
| `experiment.resume` / `experiment.cancel` | `{execution_id, worker?}` |
| `experiment.executions` | `{experiment_id?}` → `{executions: [{id, status, worker, runs: {status: count}, active}]}` |
| `experiment.runs` | `{execution_id}` → `{execution, runs: [RunRecord], active}` |
| `experiment.run` | `{run_id}` → `{run, output, environment}` |
| `experiment.results` | `{execution_id}` → `{summaries, comparisons, gates, gates_passed, reproducibility, environments, failures, rates}` |
| `experiment.compare` | `{a, b}` (execution ids) → `{metrics: [{variant, metric, a, b, comparison}], results: {same, changed}, environments: {same, diff}}` |
| `experiment.artifact_diff` | `{a, b}` (run ids) → `{identical, differences: [{path, a, b} \| {path, added, removed}]}` |
| `experiment.baseline` | `{execution_id}` → stores per-variant summaries as the baseline of the experiment name |
| `experiment.report` | `{execution_id, format: md\|csv\|json\|manifest, path?}` → `{mime, path?, content?}` |
| `experiment.export` | `{execution_id, path, include_files? = true}` → `{path, bytes, sha256}` |
| `experiment.import` | `{path}` → `{experiment_id, execution_id, runs, files_written, missing_inputs, rerunnable, producer}` |
| `experiment.iterations` / `experiment.revise` | `{experiment_id}` → loop history / `{experiment_id, definition, observation, execution_id?, gates_passed?}` → `{id, iteration}` (refused beyond the stopping rule) |
| `remote.list` | `{}` → `{remotes: [{id, name, kind, transport, url, command, enabled, has_token, last_check, …}], secret_protection}` |
| `remote.add` | `{name, kind: worker\|exchange, transport?: http\|command, url?, command?: [argv], token?, inline_content?, note?}` |
| `remote.update` / `remote.remove` / `remote.test` | `{id, …}` — `test` calls `GET /v1/info` or `<command> info` and stores `last_check` |
| `exchange.publish` | `{remote, execution_id, title?, description?, include_files? = false, offer?: {amount_minor, currency, license, terms_url?}}` → submission metadata |
| `exchange.list` / `exchange.fetch` | `{remote}` / `{remote, id}` → submissions / import result |

Event: `experiment.progress {execution_id, run_id, status, done, total}` (`status = finished` when an execution ends).

## Platform: plugins, policy, audit, data, bundles, updates (M8)

See [PLUGIN_SDK.md](PLUGIN_SDK.md), [ADMIN_GUIDE.md](ADMIN_GUIDE.md) and [PROJECT_FORMAT.md](PROJECT_FORMAT.md).

| Command | Params → result |
|---|---|
| `plugin.list` | `{}` → `{plugins: [{id, name, version, enabled, granted, permissions, hooks, signer, previous_version, failures, disabled_reason, last_error, incompatible, limits, invocations}], trusted_keys, policy, host_api, hooks, sandbox, root}` |
| `plugin.preview` | `{path}` (`.vplugin` or plugin folder) → manifest, permissions (with `sensitive`), limits, digest, signature `{key_id, trusted}`, `incompatible`, `installed`, `decision {ok, action, error?, reason?, needs_confirmation}` |
| `plugin.install` / `plugin.update` | `{path, grant?: [filesystem_read\|network], allow_untrusted?, allow_downgrade?, reinstall?}` → `{id, version, previous_version, action, signer, granted, not_granted}`; errors carry `context.reason`: `untrusted`, `policy_untrusted`, `policy_signer`, `incompatible`, `same_version`, `downgrade` |
| `plugin.enable` / `plugin.disable` / `plugin.remove` / `plugin.rollback` | `{id, keep_data?}` |
| `plugin.grant` | `{id, permissions}` → `{granted}` (sensitive grants need policy) |
| `plugin.trust` / `plugin.untrust` | `{public_key, name}` / `{key_id}` |
| `plugin.check` | `{dir}` → `{passed, checks: [{name, passed, detail}]}` |
| `plugin.run` | `{id, hook, binary_id, entry?, apply?}` → `{output: {annotations, findings, metrics, summary}, applied, ms, granted}` |
| `ops.policy` | `{}` → `{policy, source, warning, managed, machine_path, offline}` |
| `audit.list` / `audit.verify` / `audit.export` | `{limit?, action?}` → `{records, total, enabled}` / `{ok, records, first_break?}` / `{path}` |
| `data.inventory` / `data.export` / `data.delete` | `{}` → categories with bytes and files / `{dir, categories?}` → `{path}` / `{category}` |
| `crash.list` / `crash.delete` | `{}` → `{reports, enabled, allowed}` / `{file?}` |
| `project.bundle_export` | `{path, source?, privacy?: {include_binaries, include_notes, include_history, include_runtime, include_research, include_findings, include_workspace, redact_paths, binaries}, passphrase?}` → `{path, bytes, sha256, encrypted, meta}` |
| `project.bundle_inspect` | `{path, passphrase?}` → metadata (or `{encrypted, needs_passphrase}`) |
| `project.bundle_import` | `{path, target, passphrase?, overwrite?}` → `{path, verify, privacy, counts, needs_relink}` |
| `project.backups` / `project.restore` | `{}` → `{backups: [{path, bytes, at, source, verify}]}` / `{backup, target, overwrite?}` |
| `project.inspect` | `{path}` → `{schema_version, current_schema, needs_migration, newer_than_supported, migrations, verify, note}` (read-only) |
| `project.report` | `{format: md\|html\|json, path?}` → `{content}` or `{path}` |
| `update.check` | `{source}` (file or `https://` URL of a signed `ve.update/1` manifest) → `{current, version, available, url, sha256, notes, signed_by}` |

### Application updates and extension updates

| Command | Params → result |
|---|---|
| `app.update.check` | `{startup?}` → `{current, latest, update_available, prerelease, published_at, name, notes, page, setup {name, size, url}, has_checksums, signed, installable_here, repository}` (GitHub releases of `dotbinKing/vast-ether`; with `startup` it honours `check_updates_on_start` and returns `{skipped, reason, offline?}` instead of failing) |
| `app.update.download` | `{}` → `{started, version, asset}`; progress in `app.update.status` |
| `app.update.status` | `{}` → `{last_check, download {state, version, asset, received, total, path, sha256, signed_by, error}, installable_here}` |
| `app.update.install` | `{allow_unsigned?}` → `{launched, version, path}` (Windows: hashes the setup again, starts it; the app closes). Unsigned releases fail with `context.reason = "unsigned"` unless allowed |
| `source.update_all` | `{allow_untrusted?}` → `{results: [{id, kind, ok, packages?, error?, reason?}]}` |
| `source.install` | adds `dry_run`, `with_dependencies` (default true), `include_optional`, `grant`, `allow_key_change`, `enable` (default false: new installations start switched off) → `{installed, packages, plan, source, sha256, verified_hash}` |
| `source.list` | entries carry `installed_version`, `update_available`, `enabled` (null when not installed) and `dependencies` |
| `plugin.enable` / `modules.set_enabled` | also switch on the installed extensions the item needs → `also_enabled` |
| `symbols.overlay.get` / `symbols.overlay.set` | `{binary_id}` / `{binary_id, id, source, symbols: [[addr, size, name, kind]], analyze?}` |

### Kernel research (`kernel.*`, needs the Kernel Research Extension)

Without the extension every `kernel.*` command except `kernel.status` fails with a message naming it.

| Command | Params → result |
|---|---|
| `kernel.status` | `{}` → `{unlocked, plugin, dependencies, modules [{id, ready, problem, applies_here}], tools, environments, sessions, host_os}` |
| `kernel.image.import` | `{path, pdb?}` → `{binary_id, platform, identity, symbols {symbols, source}, notes}` |
| `kernel.symbols.list` / `add` / `apply` | `{}` / `{binary_id, path, force?}` / `{binary_id, frames, addresses, slide?}` |
| `kernel.env.list` / `save` / `remove` | `{}` / `{environment}` or `{symbol_dirs}` / `{id}` |
| `kernel.env.start` / `stop` / `console` / `snapshot` | `{id}` / `{id}` / `{id, from, detect?}` → `{text, next, crashes}` / `{id, action: save\|load\|list, name}` |
| `kernel.debug.open` / `call` / `close` | `{env_id \| host+port, backend: gdb\|kd, target?}` → `{session_id, …}` / `{session_id, op, symbol?, address?, …}` / `{session_id}` |
| `kernel.crash.import` / `list` | `{text \| path, source?, env_id?}` / `{}` → `{groups, crashes}` |
| `kernel.instr.analyze` | `{platform, binary_id \| path \| text, goals}` → `{analysis, fragment}` or `{plans}` |
| `kernel.build.start` / `status` | `{source_dir, engine, fragment, jobs, confirm?}` (without `confirm`: the plan) / `{job}` |
| `kernel.trace.import` / `get` | `{path \| text, format, binary_id?, title?}` / `{record_id, from, limit, query?, coverage?}` |
| `kernel.iface.scan` | `{binary_id, base_binary_id?, scan?}` → `{interfaces, count, by_reachability}` (remote first) |
| `kernel.fuzz.config` / `start` / `status` / `stop` / `import` | syz-manager configuration, start (`confirm`), job status, stop, crash import from the work directory |
| `kernel.memory.map` / `object` | `{session_id}` → `{mappings, modules}` / `{session_id, type, address}` → `{fields, size, source}` |
| `kernel.report.build` | `{title, summary?}` → `{markdown, html, record_id}` |
| `kernel.records` / `kernel.record.delete` | `{kind?}` / `{record_id}` |

`diag.selftest` `{out?}` → `{passed, failed, skipped, os_version, steps: [{name, status, detail, ms}]}`. It runs the main workflows with temporary data and writes `selftest-*.json`/`.md` (default: `<config>/selftest`).

`project.save` now also returns `backup` (the copy taken before overwriting). `settings` gained `density`, `reduce_motion`, `crash_reports`, `onboarding_done` and `workspace_presets`. `vether serve` accepts `--config-dir`.
