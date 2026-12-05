# Project format `.vether` (schema 6)

A `.vether` file is **one SQLite database** (ADR-0003). Format marker `meta.format = "vast-ether-project"`, `meta.schema_version = 3`.

## Tables

| Table | Content | Since |
|---|---|---|
| `meta` | `format`, `schema_version`, `content_sha256`, `written_at`, `written_by` | 1 |
| `manifest` | project ID, name, description, timestamps, writer version, modules used (JSON) | 1 |
| `blobs` | content-addressed storage: `sha256` (PK), `size`, `data` | 1 |
| `inputs` | input registry: artifact/binary ID, name, original path, SHA-256, size, format, architecture, `embedded`, loader model (JSON) | 1 |
| `analysis_runs`, `functions`, `analysis_chunks`, `unresolved`, `conflicts`, `import_slots` | analysis runs and results | 1 |
| `annotations`, `history`, `workspace`, `extensions` | research data, history, UI state, namespaced extension data. Annotation kinds: `note`, `label`, `bookmark`, `comment`, `highlight` (0.6.1: byte range in `target_id = hl:<offset>:<length>`, colour in `color`; older versions cannot read projects that contain highlights) | 1 |
| `assets` | ingestion provenance per path: status, file name, source path, discovery method, scan root, timestamp, importer version, size, SHA-256, format, architecture, binary ID, reason, warnings | 2 |
| `patches` | binary modifications: ID, binary, sequence, kind, description, request parameters, compiled operations (hex JSON), enabled, timestamp, VA | 3 |

The input blob is always the **original** input. Patches are stored separately and replayed when the project is opened (see [PATCHING.md](PATCHING.md)). The patch state an analysis was computed on is stored in the extension namespace `ve.patch.analysis_state`.

### Runtime tables (schema 4)

| Table | Content |
|---|---|
| `runtime_runs` | `run_id`, `binary_id`, `sample_sha256`, `provider`, `status`, `started_at`, `ended_at`, `replay_of`, `manifest` (JSON `ve.run/1`), `trace_index` (JSON), `trace_digest` |
| `runtime_trace_chunks` | `run_id`, `chunk`, `sha256`, `first_seq`, `last_seq`, `events` — chunk bytes (zlib JSON lines) live in `blobs` |
| `runtime_audit` | `run_id`, `seq`, `entry` (hash-chained audit entry) |

Loading verifies every chunk's SHA-256, the trace index digest and the manifest's `trace_digest`. Replay inputs (stdin, input files, ≤ 4 MiB per run) are kept in the extension namespace `ve.runtime.inputs`. All three tables are covered by the content digest.

## Bulk data chunks

Instructions, basic blocks and xrefs are encoded with a binary codec (`ve-project/src/codec.rs`) and deflate-compressed: magic `VEC1`, kind, count, then records with delta/ZigZag varints and stable byte codes for enums. Loading checks headers, counts, lengths (1–15 bytes per instruction), enum codes and a decompression limit (zip bomb protection).

## Writing

1. New file `.<name>.tmp-<uuid>` in the target directory, `journal_mode=DELETE`, `synchronous=FULL`.
2. Everything is written in one transaction; the content digest is computed and stored in `meta`; commit.
3. Atomic rename over the target. On error the temporary file is removed and an existing project stays unchanged.

## Reading and integrity

1. Format marker and schema version (newer than supported → `version_mismatch`; older → migration of an in-memory copy; the file on disk is untouched until it is saved again).
2. `PRAGMA integrity_check`.
3. SHA-256 of every blob.
4. SHA-256 digest over all structured tables in a fixed order, computed with the table list of the **stored** schema version before migration (so schema-1 and schema-2 files stay verifiable). Any manipulation is reported as `integrity_failure`.

## Migrations

| From → to | Change |
|---|---|
| 1 → 2 | `assets` table; existing inputs become assets with `discovered_via = 'migration'` so provenance is never empty |
| 2 → 3 | `patches` table |

A real schema-1 project written by v0.1.0-alpha.1 is kept as a fixture (`tests/fixtures/projects/m1-schema1.vether`) and must load with its label and note intact.

## Selective export

`embed_binaries = false` stores only hash, path and the loader model. On opening, the original path is tried with a hash check; otherwise the binary is "unlinked" and can be reconnected with `binary.relink` (the hash must match). Function lists, notes and graph structure remain available without bytes; patches are kept and replayed after relinking.

## Extensions

Later data (SSA, traces, findings, …) gets new chunk kinds, tables via migrations or `extensions` namespaces. Unknown chunk kinds are not interpreted by older versions but stay covered by the digest.

### Research tables (schema 5)

| Table | Content |
|---|---|
| `research_records` | `record_id` (`rsr:<kind>:<timestamp><n>`), `binary_id`, `kind` (`explore`, `checkpoint`, `compare`, `concolic`, `taint`), `engine` (`ve.symex/1`), `created_at`, `title`, `body` (JSON) |

Checkpoint bodies hold the complete explorer state and can be restored with `research.explore.restore`. The table is covered by the content digest. Schema 4 files migrate by creating the empty table.

### Vulnerability tables (schema 6)

| Table | Content |
|---|---|
| `vuln_records` | `record_id` (`F-…` finding / `C-…` campaign), `kind` (`finding`, `campaign`), `binary_id`, `status`, `created_at`, `updated_at`, `body` (JSON: `ve.finding/1` or `ve.validation/1`); index on `(kind, binary_id)` |

Campaigns that were still running when the project was saved are stored as `cancelled`. The table is covered by the content digest. Schema 5 files migrate by creating the empty table.

## Application data outside projects (M7)

These files live in the configuration directory (`%APPDATA%\io.vastether.desktop` on Windows), not in `.vether` projects:

| File | Content |
|---|---|
| `experiments.db` | SQLite: datasets, experiment definitions, executions, runs (metrics, outputs, retry history), environments, baselines, validation-loop iterations. Schema version in `meta`. |
| `experiment-inputs/<sha256>` | Dataset files extracted from imported bundles. |
| `remotes.json` | User-registered workers and exchanges (no secrets). |
| `secrets.json` | Remote tokens: DPAPI-encrypted for the current Windows user; elsewhere a file readable only by its owner. |
| `*.vexp` (anywhere) | Experiment bundles, `ve.experiment-bundle/1`: gzip-compressed JSON with a SHA-256 over the canonical payload. |

## Platform data (M8)

| File | Content |
|---|---|
| `plugins/plugins.json` | Installed plugins: version, enabled, granted permissions, signer, digest, previous version, failure count; trusted publisher keys. |
| `plugins/<id>/<version>/` | Unpacked plugin files (current and previous version); `plugins/<id>/data/` is the plugin's working folder. |
| `audit.log` | Hash-chained audit records (JSON lines): `{seq, at, action, target, detail, prev, hash}`; `hash = sha256(canonical record without hash)`. A pruned log starts with an `audit.checkpoint` record. |
| `backups/<project>.<timestamp>.vether` (+ `.vether.json`) | Copy of a project file taken before it was overwritten, with its source path. |
| `crash/crash-*.json` | Opt-in local crash reports (`ve.crash/1`). |
| `policy.json` | Optional user policy (`ve.policy/1`); the machine policy lives in `%ProgramData%\VAST ETHER\policy.json`. |

### Project bundles (`ve.project-bundle/1`, `.vebundle`)

Gzip-compressed JSON: `{schema, sha256, payload}`. The payload contains:
- `name`, `exported_at`, `producer {version, os}`
- `source {schema_version, content_sha256}`
- `project {schema_version, content_sha256, bytes, sha256}`
- `privacy` (the options applied), `counts`, `inputs [{name, sha256, size, format, arch, embedded}]`
- `project_b64`: a complete, verified `.vether` file

`sha256` covers the canonical payload; `project.sha256` covers the embedded file.

An encrypted bundle wraps the gzip file in `ve.encrypted/1`:
- fields: `{schema, label, kdf {alg: argon2id, m_kib, t, p, salt}, cipher: xchacha20poly1305, nonce, ciphertext}`
- the schema and label are authenticated as associated data
- KDF parameters are bounded on import
