# M6 gap assessment — Knowledge Base

Baseline: v0.5.0-alpha.1 (M1–M5). Assessed 2026-11-28.

| Requirement | Existing code | Missing | Dependencies |
|---|---|---|---|
| 6.1 Canonical IDs, provenance, migrations, immutable artifacts | `BinaryId` / SHA-256 per binary, content-addressed blobs in `.vether`, M5 finding fingerprints, project migrations 1–6 | Stable IDs for every entity kind across projects, provenance on every relationship, versioned ingests, a migratable cross-project store | new crate `ve-knowledge` |
| 6.2 Unified Analysis Graph | Per-binary CFG / call graph (`ve-analysis`), xrefs, project links (DLL ↔ importer), runtime coverage, taint flows, finding evidence — each in its own store | One typed graph; static vs. dynamic edges kept apart; conflicting claims; incremental, idempotent updates; bounded/cycle-safe traversal; export/import with integrity checks | `ve-knowledge`, `ve-services` |
| 6.3 Knowledge base | PE toolchain hints, ELF sections, symbols and user renames, observed API calls, M5 findings; beginner glossary (unrelated, UI text) | Fingerprints, cross-project matching with evidence, no reuse across versions, search/filters/saved queries, provenance drill-down, retention | `ve-knowledge` |
| 6.4 State DB | Exploration checkpoints (M4, research records), breakpoint register events (M3 traces) | Immutable states with snapshot/delta storage, predicates, environment metadata, ancestry, compression, GC, quota, checksums, documented sync rules | `ve-knowledge::state` |
| 6.5 UI | Docking workspace, `GraphCanvas` (ELK layout, zoom/drag), inspector panels | Knowledge Explorer, Graph Workspace, Evidence Inspector, State Diff, Provenance Timeline, Cross-Project Search with linked selection and progressive loading | `apps/desktop` |
| Acceptance tests | Fixture programs (vuln, runtime), Docker runtime tests, Playwright | Ingest M2–M5 into one graph and query a function end to end; restore states; updated binary; migrations, interrupted writes, duplicates, conflicts, export/import | tests |

Decision: the graph is a **derived, cross-project index** in the configuration directory, filled by explicit ingests; project files remain the source of truth. This keeps `.vether` files portable and makes the graph rebuildable.
