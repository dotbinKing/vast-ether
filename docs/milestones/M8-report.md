# M8 report — Enterprise research platform and ecosystem (v0.8.0-alpha.1)

## Implementation summary

| Area | Paths |
|---|---|
| Plugin protocol, manifest, packages, signatures, registry, runner, conformance | `crates/ve-plugin/src/{manifest,package,signing,registry,runner,conformance}.rs` |
| Rust SDK | `crates/ve-plugin-sdk/src/lib.rs` |
| Reference plugins, misbehaving test plugin, lifecycle tests | `plugins/ve-plugin-reference/` |
| Python reference plugin; Rust template | `plugins/python-api-risk/`, `plugins/template-rust/` |
| Plugin tools and memory-limiting launcher | `crates/ve-cli/src/main.rs` (`plugin keygen\|pack\|check\|inspect`, `plugin-sandbox`) |
| Policy, audit, data controls, crash reports, plugin commands, policy/audit wrapper for M7 remotes | `crates/ve-services/src/ops/{policy,audit,data,crash,plugins,mod}.rs` |
| Bundles, backups, migration preview, reports; encryption | `crates/ve-services/src/bundles.rs`, `crypto.rs` |
| 30 commands | `ve-module-api/src/events.rs`, `module-sdk/src/contract.ts`, `ve-services/src/commands.rs` |
| Migration notes | `crates/ve-project/src/schema.rs` (`MIGRATION_NOTES`) |
| Job-manager ordering fix | `crates/ve-module-host/src/jobs.rs` |
| Detached windows, sync bus, presets, appearance | `apps/desktop/src/core/{windows,sync,appearance}.ts`, `shell/Windows.tsx`, `main.tsx` |
| Panels, onboarding, settings | `apps/desktop/src/views/{PlatformViews,Onboarding,SettingsView}.tsx` |
| Theme contrast | `packages/theme-sdk` (`contrastRatio`, `contrastProblems`), `themes/*/theme.json` |
| Tauri capability for detached windows | `apps/desktop/src-tauri/capabilities/default.json` |
| Installer | plugin and sample component, code-signing hook (`tooling/installer/windows`) |
| Samples | `samples/`, `crates/ve-cli/examples/make_samples.rs` |
| Docs | `docs/{USER_MANUAL,ADMIN_GUIDE,DEVELOPER_HANDBOOK,PLUGIN_SDK,TROUBLESHOOTING,SUPPORT_MATRIX,THREAT_MODEL,RELEASE_CHECKLIST}.md` |

## Decisions and trade-offs

- **Plugins: one process per call, not a long-lived server.**
  - Gains: maximal crash isolation, trivial resource accounting, no shared state between calls, plugins easy to write in any language.
  - Cost: start-up per call (5–15 ms for the Rust reference plugin).
  - Hooks are coarse: one function, one binary.
- **Memory limits through `vether plugin-sandbox`.**
  - The launcher limits itself, then becomes the plugin: `exec` with `RLIMIT_DATA` on Linux; on Windows a Job Object with kill-on-close is inherited.
  - It reuses the M7 worker mechanism, so no new native code was needed.
- **OS sandbox follows the grants.**
  - The launcher applies confinement to itself before it becomes the plugin, so the plugin cannot undo it.
  - Linux: a user and network namespace without `network`; Landlock limits files to the plugin's folders and system locations without `filesystem_read`. Landlock TCP rules apply when user namespaces are disabled.
  - Windows: AppContainer, opt-in because interpreter plugins need an interpreter readable by application packages, and because it has not yet been run on Windows hardware.
  - Trust (signatures, confirmation, restricted signers) and data minimisation stay in place on top.
- **Policy fails closed.** An invalid policy file yields the locked-down policy plus a visible warning: silently ignoring an organisation's restrictions would be worse than a temporarily limited product.
- **Audit log as a hash chain in a plain file.** It is readable with any tool and needs no database. Retention prunes with a checkpoint, so deletion stays detectable. It is not protected against a local administrator, which is documented.
- **Bundles embed a verified `.vether` file** instead of a new data format. Privacy filters run on the loaded project and the result is saved and verified, so imports reuse the existing loader, migrations and verification.
- **Detached windows have their own UI store** and sync selection and refresh over `BroadcastChannel`.
  - Only the main window consumes core events: one consumer, so events are never split between windows.
  - Closing is tied to the announcing page instance, so a reloaded window does not report a stale close.
- **Updates are manual by design** (offline-first): signed manifests only, verification only, no download or installation.

## Commands and results (2026-11-30, Linux container)

| Command | Result |
|---|---|
| `cargo fmt --all`, `cargo clippy --workspace --all-targets -- -D warnings` | clean |
| `RUSTC_BOOTSTRAP=1 cargo clippy --target x86_64-pc-windows-gnu -Zbuild-std … -p ve-foundation -p ve-plugin -p ve-plugin-sdk -p ve-plugin-reference -p ve-services -p ve-cli -p ve-module-host --all-targets -- -D warnings` | clean |
| `cargo test --workspace` (Docker running) | all pass |
| `cargo test -p ve-plugin-reference` | lifecycle (install, trust, update, rollback, downgrade, tamper, forged signature, 4 kinds of incompatibility, disable, permissions, removal) and faults (crash, timeout ≤ 5 s, garbage, oversized reply, auto-disable after 3, memory quota through the sandbox) pass |
| `cargo test -p ve-cli --test m8_platform` | 2 pass (plugins, audit, bundles with privacy and encryption, backups, migration preview, reports, data; policy restrictions and fail-closed policy) |
| `cargo test -p ve-cli --test m8_load` | 113 binaries, 44 011 functions: ingest and analysis 10.3 s, save 8.8 s, open 7.1 s, search over 40 binaries 12 ms; 74 MB project (debug build) |
| `vether plugin check` on the 3 bundled plugins | 10/10, 9/9, 9/9 |
| `pnpm typecheck`, `pnpm test` | clean; 25 unit tests, including the theme contrast test |
| `npx playwright test` | 16 passed, including `m8-platform` (run twice, stable) |
| axe-core WCAG 2 A/AA on the Plugins, Data & Privacy and Bundles panels | 0 violations (after raising `text.faint`; before: 34 contrast failures) |
| Frame times while zooming the CFG (Chromium, software rendering) | p50 16.7 ms, p95 16.7 ms, max 16.8 ms |

## UI verification (`e2e/m8-platform.spec.ts`; screenshots `target/e2e-screenshots/m8-*.png`)

1. Fresh configuration: the welcome guide is shown, then dismissed.
2. Import `v_stack.exe` (PE), analyse it, go to `greet`, open the Control Flow graph and measure frame times while zooming.
3. Plugins:
   - Install: the unsigned package needs a confirmation.
   - Run on `greet`: metrics appear and a comment is saved into the project.
   - Update to 1.1.0: rollback is offered.
   - A package for API 2.x is rejected with its reason.
   - Disable: the card is switched off and its run button disabled.
4. Data & Privacy: audit records `plugin.install`, `plugin.disable`, and the chain is intact; the inventory is listed.
5. Save the project; export an encrypted bundle without binaries; inspect it: the passphrase is required, the checksum verified, and the binary marked not included. Preview the Markdown report.
6. Detach Functions into its own window. Selecting `main` there updates the main window's Properties panel.
7. Return the panel, detach it again, save the preset “two monitors”.
8. Reload the main window: the detached window is reopened from the session, and *Return to main window* puts the panel back.
9. Accessibility checks of the three new panels.

## Acceptance criteria

| Criterion | Status |
|---|---|
| From a fresh install: import a PE, analyse it, inspect graph/trace/finding views, run an experiment, export a report | **Partly verified.** Every step passes in the E2E suites against the real core (M2 PE, M3 traces, M5 findings, M7 experiments, M8 report). The **installed Windows build was not run on Windows hardware** in this environment. |
| Detachable analysis window on a second monitor, layout restored after restart | **Partly verified.** Detach, sync, geometry persistence and restore after reload pass in Chromium (browser windows). The native Tauri window path is implemented (capability, `WebviewWindow`, monitor name) but **not run on a real multi-monitor Windows setup**. |
| Plugin install, disable, update, compatibility rejection, safe failure handling | **Met**: backend tests, UI test, conformance suite. |
| Installer, migration, recovery, offline mode, accessibility and performance checks | **Partly met.** The installer is built (component, signing hook). Migration preview and backup/restore are tested. Offline: no network by default, verified by design and tests. Accessibility is checked on the new panels only. Performance: frame-time and load tests. The **installer has not been executed on Windows** here. |

**Acceptance aid.** `vether selftest`, or *Settings → Self-test*, runs the fresh-install workflow on the target machine: PE import and analysis, graph, decompiler, findings, plugin in its sandbox, experiment on a worker process, bundle round trip, report, audit. It writes JSON and Markdown evidence. It passes on Linux. On Windows it is the first item of the release checklist and is still to be run there.

### Unmet or partial release criteria (explicit)

1. No native run on Windows 10/11 in this environment: installer, DPI 100–250 %, mixed-DPI monitors, standard (restricted) account, missing optional tooling. A manual checklist is in `docs/RELEASE_CHECKLIST.md`.
2. Release binaries are **unsigned**. Only the code-signing hook exists; there is no certificate.
3. **OS sandbox for native plugins is partly met.**
   - Linux: network namespace and Landlock enforce the `network` and `filesystem_read` permissions; tests check both directions.
   - Windows: AppContainer mode exists only opt-in (`plugins.windows_appcontainer`). It is cross-compiled and checked with Clippy, but **not run on Windows hardware**. Without it, Windows plugins are not confined beyond time, memory, output, environment and working folder.
4. No at-rest encryption of local databases (`experiments.db`, `knowledge.db`) or project files. Bundles are encrypted, and tokens use DPAPI.
5. Crash diagnostics cover panics in the Rust core (local JSON reports); there are no native minidumps of the WebView or the process.
6. No release signing key is shipped, so update checks work only with organisation-configured keys.
7. Accessibility audit (axe) covers the new panels; existing panels were not audited. Windows High Contrast and full keyboard-only coverage are not verified.
8. Reports: no native PDF generation (print-to-PDF from HTML).
9. No telemetry exists, so “telemetry opt-in” is satisfied by absence.

## Migration notes

- No project schema change (schema 6).
- New files in the configuration directory: `plugins/`, `audit.log`, `backups/`, `crash/`, optionally `policy.json`.
- The first save of an existing project now leaves a backup.
- New settings fields with defaults: `density`, `reduce_motion`, `crash_reports` (false), `onboarding_done` (false: the welcome guide appears once), `workspace_presets`.
- Experiment, remote and exchange commands are now subject to policy and audited. Without a policy file, behaviour is unchanged.
- `text.faint` is brighter in both built-in themes; custom themes are unaffected.

## Integration contract for the next milestone

M8 completes the roadmap. Follow-up work should build on these contracts:

- **Plugin protocol.**
  - New hooks are protocol minor versions: add the name to `HOOKS`, build its input in `build_input`, and extend the conformance sample input.
  - Candidate hooks: `experiment.task` (the M7 worker shape), `report.section`, `finding.enrich`.
  - Breaking changes require a new major (`ve.plugin/2`) and must keep v1 plugins running or reject them with a clear reason.
- **Marketplace (M7 extension point).** `Marketplace::quote/purchase` and the reserved exchange endpoints remain the place to add buying results. Policy `remotes.allow_publish` and the audit log already cover publishing.
- **Policy.** New restrictions are added as fields with permissive defaults. `locked_down()` must restrict them, and the admin guide must list them.
- **Windows.** A new panel joins cross-window sync by adding its selection key to `core/sync.ts`.
- **Sandboxing.** An AppContainer launcher can replace `plugin-sandbox` without protocol changes; manifests would then declare required capabilities.
