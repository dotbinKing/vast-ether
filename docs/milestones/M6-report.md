# M6 report — Knowledge Base (v0.6.0-alpha.1)

## Implementation summary

| Area | Paths |
|---|---|
| Graph model, IDs, provenance, batches | `crates/ve-knowledge/src/model.rs` |
| Graph store + knowledge base (SQLite, schema 2, migrations, queries, fingerprints, retention, export/import) | `crates/ve-knowledge/src/store.rs` |
| State DB (snapshots, deltas, checksums, diff, quota, GC) | `crates/ve-knowledge/src/state.rs` |
| Ingestion of M2–M5 data, 17 `kb.*` / `state.*` commands | `crates/ve-services/src/knowledge.rs`, `commands.rs`, `crates/ve-module-api/src/events.rs`, `packages/module-sdk/src/contract.ts` |
| UI | `apps/desktop/src/views/KnowledgeViews.tsx`, `core/store.ts` (`kbSelected`), `packages/workspace/src/layout.ts` (layout 9), `App.tsx`, `core/commands.ts`, `shell/Chrome.tsx`, `knowledge/concepts.ts`, `styles.css` |
| Tests | `crates/ve-knowledge/tests/{graph,states}.rs`, `crates/ve-services/tests/m6_knowledge.rs`, `apps/desktop/e2e/m6-knowledge.spec.ts` |
| Docs | `docs/KNOWLEDGE.md`, `docs/API.md`, `docs/ARCHITECTURE.md`, `README.md`, `CHANGELOG.md`, `docs/ROADMAP.md`, `docs/releases/v0.6.0-alpha.1.md` |

## Decisions and trade-offs

- **Derived index, not a second source of truth.** The graph lives in `config_dir/knowledge.db` and is filled by explicit, idempotent ingests. Project files stay portable and authoritative; the graph can be rebuilt. Cost: ingest is a user action (or a `kb.ingest` call), not automatic.
- **Identity from content.** Function IDs include the binary hash, so versions can never share results. Similarity between versions is an explicit `similar_to` edge with evidence and confidence, never a merge.
- **Edge identity includes tool and origin.** The same call edge from static analysis and from a run are two edges; the UI groups them but never collapses them. Disagreeing properties are claims with their own provenance.
- **SQLite, not a graph database.** Indexed adjacency tables plus bounded BFS in Rust are enough at project scale (≈10⁵–10⁶ edges), keep the offline single-file deployment and reuse the existing `rusqlite` dependency.
- **States outside the graph.** State contents are large and change-heavy; they live in `states.db` as snapshot/delta chains, and the graph holds only state nodes and ancestry edges. A full snapshot every 16 levels bounds restore cost; deltas keep storage small.
- **Quota evicts whole groups.** Cutting a delta chain would make later states unrestorable, so eviction removes complete, unpinned groups, oldest first.

## Commands and results (2026-11-28, Linux container, Docker available)

| Command | Result |
|---|---|
| `cargo clippy --workspace --all-targets -- -D warnings` | clean |
| `cargo test --workspace` | **253 passed, 0 failed** (245 at M5 + 8 new) |
| `cargo test -p ve-knowledge` | 7 passed: idempotent/incremental/cycle-safe/conflicting claims/timeline; referential integrity + interrupted writes (`fail_after`); export/import + tampered file rejected; fingerprints across versions; V1 → V2 migration, saved queries, retention + artifact sweep; snapshots/deltas/restore/diff/corruption detected; quota |
| `cargo test -p ve-services --test m6_knowledge` | 1 passed (acceptance, below) |
| `pnpm -r exec tsc --noEmit` | clean |
| `pnpm -r test` (vitest) | 24 passed |
| `npx playwright test` | **12 passed** (11 earlier specs + `m6-knowledge`) |

### Acceptance test (`m6_knowledge.rs`)

1. Import `v_stack`, run M2 analysis, M4 taint (`argv[1]` → `strcpy`), M5 scan, an isolated Docker run with a breakpoint at `greet`, M5 triage; `kb.ingest` → > 20 facts.
2. Ingest again → `added == 0` (duplicate ingestion).
3. `kb.search greet` finds `fn:<sha16>:<entry>`; `kb.function` returns its blocks, one static taint instruction, the `stack_overflow` finding with **static and dynamic** evidence edges, and the dynamic coverage observation.
4. `state.get` for the breakpoint state restores through the chain with `verified: true`; `pc` is the breakpoint, `reg:rdi` present.
5. `kb.neighbors` and the edge “why” return tool and origin.
6. Copy `v_stack_fixed` as an updated `v_stack`, analyse, ingest → `version_of` / `similar_to` edges added; the new `greet` has **no** findings; `kb.matches` lists the old `greet` with `same_binary: false`.
7. Re-ingest → `added == 0` (incremental update).
8. `kb.export` → `kb.import` into a fresh store → identical node count; the function view (taint) is intact.

## UI verification

Playwright (`m6-knowledge.spec.ts`, Chrome, 1600×1000) against the real backend: new project, import `v_stack`, findings scan, import `v_cmd`, Knowledge Explorer → Ingest → search `greet` → Evidence Inspector shows the name claim, `affects` (derived, from the finding), calls, contains, and the “why?” card (asserted by `ve.vuln 0.6.0-alpha.1`, origin, confidence, scope, evidence) → Graph Workspace renders the neighbourhood with origin-coded edges → Provenance Timeline lists the analysis ingest → Cross-Project Search shows library candidates shared by both binaries → State Diff panel renders → second ingest reports “nothing changed”. Screenshots: `target/e2e-screenshots/m6-*.png`.

## Limitations

- Search uses SQL `LIKE`, not ranked full-text search.
- Fingerprints are exact hashes of coarse features; there is no fuzzy (edit-distance) function matching yet, and “patterns” are limited to fingerprints.
- Instruction nodes exist only for taint and finding locations.
- Ingest is explicit, not triggered automatically after jobs.
- The Graph Workspace shows a few hundred nodes at a time (truncated, expandable).
- States from Windows (Debug API) runs are ingested the same way, but only Linux Docker runs were exercised end to end here.

## Migration notes

- New files `knowledge.db` and `states.db` appear in the configuration directory on first use; nothing is migrated from projects automatically — use **Ingest project**.
- `.vether` schema is unchanged (6).
- Workspace layout version 9 resets saved layouts once.
- The knowledge store starts at schema 2; a schema-1 store (pre-release development builds) is migrated in place.

## Contract for the next milestone (M7 — Experiments)

- Experiments can reference any graph entity by its canonical ID (`fn:…`, `finding:…`, `state:…`) and record their results as an ingest with `source: experiment`, `origin: derived`, and `experiment:<id>` nodes linked with `evidence` edges.
- `kb.export` scopes and `ve.graph/1` files are the exchange format for benchmark corpora; imports are verified and idempotent.
- State DB groups (`exp-*`, `run-*`) provide reproducible starting states; `state.get` guarantees integrity before an experiment uses a state.
- Version separation is a hard invariant: experiment results apply to one binary hash; comparisons across versions go through `similar_to` / `kb.matches` with their evidence.
