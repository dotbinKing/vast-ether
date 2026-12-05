# Knowledge base, analysis graph and state DB (M6)

VAST ETHER keeps everything it has learned about binaries in one queryable,
provenance-aware graph shared across projects. A separate state DB stores
program states (exploration checkpoints, register snapshots from isolated runs)
as immutable snapshots and deltas. Both live in the configuration directory, next
to the settings:

| File | Content | Crate |
|---|---|---|
| `knowledge.db` | Unified Analysis Graph + knowledge base (SQLite, schema 2) | `ve-knowledge::Store` |
| `states.db` | State DB (SQLite, zlib-compressed blobs) | `ve-knowledge::StateDb` |

Project files (`.vether`) stay the source of truth for project data. The graph is a
derived, cross-project index that you fill explicitly with **Ingest project**
(`kb.ingest`). Deleting `knowledge.db` loses no original evidence; it can be
rebuilt from the projects.

## Identity

Every node has a canonical, stable ID derived from content, never from a database
row number:

| Kind | ID | Notes |
|---|---|---|
| binary | `bin:<sha256>` | the file content is the identity; a rebuilt file is a new binary |
| function | `fn:<sha16>:<entry hex>` | scoped to the binary hash, so two versions never share a function node |
| block / instruction | `blk:<sha16>:<va>` / `insn:<sha16>:<va>` | |
| api | `api:<lower-case name>` | decorations (`@plt`, `__imp_`, A/W suffix) are normalised |
| library | `lib:<lower-case file name>` | |
| run / event | `run:<id>` / `evt:<run>:<seq>` | |
| state | `state:<group>:<local>` | mirrors the state DB |
| exploration | `exp:<record id>` | |
| finding / campaign | `finding:<fingerprint>` / `campaign:<id>` | the M5 fingerprint, stable across re-scans |
| cwe | `cwe:<n>` | |
| project | `project:<id>` | |

Edges are identified by `sha256(src, kind, dst, tool, origin)`: the *same*
relationship asserted by a static tool and observed at run time is stored as two
edges, so static guesses and runtime observations never merge. Node properties
that tools disagree on are kept as separate **claims** (`key`, `value`, `tool`,
`origin`, `confidence`, `scope`); the inspector shows conflicting claims side by
side instead of picking one.

Raw evidence (an analysis summary, a sanitizer report, a crash record) is stored
as an immutable, content-addressed **artifact** (`sha256` of the bytes); edges and
claims reference artifacts by hash, and every read re-checks the hash.

## Provenance

Every edge and claim carries `tool`, `tool_version`, `origin`
(`static` | `dynamic` | `derived` | `manual`), `confidence` (0–1), `scope`
(binary hash, run id or project) and `evidence` (artifact hashes or source
references). Each write is an **ingest** with `(source, scope, version)`;
ingests are unique, so re-ingesting unchanged results adds nothing
(`unchanged: true`). The `touches` table links every node to the ingests that
asserted it, nodes or edges or claims — that is the provenance timeline.

## What gets ingested (`kb.ingest`)

| Part | Source | Nodes / edges |
|---|---|---|
| `analysis` (per binary) | M2 static analysis | binary, functions, blocks; contains, flow, calls, imports, api calls; name/compiler/export claims (user renames as `manual`); function fingerprints; summary artifact |
| `versions` | binaries in the graph | `version_of` + `similar_to` (with evidence and confidence) to *earlier* binaries of the same name |
| `links` | project links (DLL ↔ importer) | `resolves_to`, `depends_on` |
| `runs` (per run) | M3 isolated runs | run, `executes`, `observed` functions (coverage) and APIs (dynamic), crash/exception events, breakpoint register snapshots → state group `run-<id>` |
| `research` (per record) | M4 taint / exploration | instruction nodes with `taints` edges (static, `props.function`), dynamic taint `observed`, exploration + checkpoints → state group `exp-<record>` |
| `findings` | M5 findings and campaigns | finding, `affects` function/instruction, `classifies` CWE, `evidence` edges whose origin follows the evidence kind, campaigns `validates` + `evidence` → runs |

Every part has its own version string (a digest of its input); only parts whose
input changed are written, so a re-analysis or a new run is an incremental update.

## Versions and cross-project matching

A rebuilt or updated binary has a new hash and therefore new function nodes.
Results are **never** silently carried over from one version to another: a
finding on the old `greet` does not appear on the new `greet`. Instead, the
versions part links the binaries (`version_of`) and functions with equal
fingerprints (`similar_to`), each with the evidence (`structure`, `calls`, `name`)
and a confidence. `kb.matches` lists candidates across all projects in the graph
with `same_binary`, `same_name`, the evidence and a note that results must be
re-validated. `kb.libraries` lists fingerprints shared by several binaries
(statically linked library routines and duplicated helpers).

Fingerprints: `structure` = sha256(sorted block sizes, flow-edge count, sorted
library calls), only for functions with ≥ 2 blocks or ≥ 8 instructions;
`calls` = sha256(sorted library calls); `name` = the symbol name when it is not
auto-generated.

## Queries

- `kb.search` — text over IDs, labels and properties; filters by kind, origin
  (nodes with at least one edge of that origin) and scope; paging.
- `kb.node` — node with claims, conflicting claim keys, edge counts per kind and
  timeline.
- `kb.edges` — edges of a node by direction and kind with paging; with `edge`,
  returns that edge, both endpoints and its evidence artifacts ("why does this
  relationship exist?").
- `kb.neighbors` — bounded breadth-first neighbourhood (depth ≤ 6, `max_nodes`),
  filtered by edge and node kinds, cycle-safe (visited set), with `truncated`.
- `kb.function` — one function across all evidence: blocks and flow, callers and
  callees, dynamic observations, taint instructions, findings with their evidence
  edges and validating campaigns, similar functions.
- Saved queries (`kb.queries`), retention (`kb.retention`: forget a scope, prune
  runs older than N days; artifacts no longer referenced are removed).

## Export / import

`kb.export` writes `ve.graph/1` JSON lines: a header
`{schema, store_schema, scope, counts, sha256}` and then one record per node,
edge, claim, fingerprint and artifact. `kb.import` verifies the schema version,
the body checksum and that every edge and claim refers to a node present in the
file or the store **before** writing; the import itself is an ingest
(`source: import`, `version: <body sha256>`), so importing the same file twice
adds nothing.

## Integrity

- Each ingest runs in one SQLite transaction. A failure in the middle (tested with
  the `fail_after` hook) leaves the store exactly as before.
- Edges and claims must reference existing nodes, checked inside the transaction.
- Schema migrations are ordered (`V1` → `V2`) and recorded in `meta.schema`; the
  migration test opens a V1 database written by the previous code path.

## State DB

| Concept | Implementation |
|---|---|
| State | `StateMap` — ordered `key → value` strings (`rax`, `mem:0x7ff…`, `sym:input[0]`, …) plus path predicates and metadata |
| Group | one source: an exploration record or a run; environment metadata (provider, image, binary hash) |
| Storage | full snapshot every 16 levels, otherwise a delta to the parent (set/removed keys, predicate changes), zlib-compressed |
| Integrity | sha256 checksum of the canonical full state stored per state and re-checked after every restore step |
| Ancestry | `parent`, `depth`; `state.diff` reports whether B is a child of A (or vice versa), in the same group, or unrelated |
| Retention | quota per database; whole unpinned groups are evicted oldest first (chains are never cut); `pin`; `gc` restores and verifies every state and removes orphans and empty groups |
| Idempotency | a group is written once; writing the same group again is a no-op |

**Sync rules.** The event logs of runs (`runtime.*`) and the project database stay
authoritative for their data; the state DB only stores *states*. The graph holds a
`state` node per stored state (`has_state`, `parent_state` edges) and no state
contents. Ingest writes the state DB first and the graph second; if the graph write
fails, re-ingesting is safe because both writes are idempotent.

## UI

| Panel | What it does |
|---|---|
| Knowledge Explorer | stats by origin, search with kind/origin filters, saved queries, ingest, export/import, retention, state DB maintenance, recent ingests |
| Graph Workspace | neighbourhood of the selected node (depth 1–3, relation filter); double-click expands a node progressively; edge colour and dash show the origin |
| Evidence Inspector | claims with conflicts highlighted, relationships grouped by kind and direction, “why?” per edge (tool, version, origin, confidence, scope, evidence artifacts with verified checksums), jump to code |
| Provenance Timeline | ingests that asserted the selected node, oldest first |
| Cross-Project Search | similar functions with similarity, evidence and version caveat; library candidates |
| State Diff | state groups → states → diff A/B after a verified restore, with predicate changes |

All panels share one selection (`kbSelected`).

## Limitations

- Graph search is SQL `LIKE` over labels/IDs/properties, not full-text ranking.
- Fingerprints are exact hashes of coarse features; near-matches (one changed
  block) are found only through `calls`/`name` evidence.
- Instruction nodes are created for taint and finding locations only, not for every
  instruction; blocks carry the CFG.
- Ingest is explicit (button or `kb.ingest`), not automatic after each job.
- The Graph Workspace lays out at most a few hundred nodes; larger neighbourhoods
  are truncated and expanded on demand.
