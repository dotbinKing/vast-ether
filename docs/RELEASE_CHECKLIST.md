# Release checklist

Mark every item; a release is not "enterprise ready" because the UI looks finished.

## Build and tests (automated)
- [ ] `cargo fmt --all --check`, `cargo clippy --workspace --all-targets -D warnings`
- [ ] `cargo test --workspace` (Docker running for runtime tests)
- [ ] Windows cross-check: `RUSTC_BOOTSTRAP=1 cargo clippy --target x86_64-pc-windows-gnu -Zbuild-std=std,panic_abort -p ve-foundation -p ve-services -p ve-cli -p ve-plugin -p ve-plugin-reference -- -D warnings`
- [ ] `pnpm typecheck`, `pnpm test`
- [ ] `npx playwright test` (all scenarios, including M8: plugins, bundles, detached windows, axe accessibility, frame times)
- [ ] Load test `cargo test -p ve-cli --test m8_load` within budgets (`target/m8-load.json`)
- [ ] `vether plugin check` passes for the reference plugins and the template
- [ ] Threat model reviewed for new boundaries (`docs/THREAT_MODEL.md`)

## Packaging
- [ ] Version bumped in `Cargo.toml`, `package.json`, `apps/desktop/package.json`, `tauri.conf.json`
- [ ] Installer built (`tooling/installer/windows/build-installer.sh`), `SHA256SUMS` generated
- [ ] Binaries and setup signed (`VE_SIGN_CMD`), or the release notes state that they are unsigned
- [ ] `THIRD_PARTY_LICENSES.md` current

## Manual on Windows 10 and 11 (record the result in the release notes)
- [ ] `vether selftest --out <folder>`, or *Settings → Self-test*: all steps passed (attach `selftest-*.md`)
- [ ] Fresh install as a standard user: import a PE → analyse → CFG / trace / findings → run an experiment → export a report
- [ ] Silent install `/S`, uninstall leaves no program files
- [ ] 100 %, 150 %, 200 % scaling; two monitors with different scaling: detach a panel to the second monitor, restart, layout restored
- [ ] Plugin install / disable / update / incompatible package rejected / crashing plugin disabled
- [ ] Open a project from the previous release (migration preview, backup taken on save); recover a backup
- [ ] Offline: no network adapter, everything except remotes and update checks works
- [ ] Missing optional tooling (no Docker, no WSL, no solver): clear messages, nothing crashes
- [ ] Machine policy applied (and an invalid policy locks down with a warning)
- [ ] Keyboard-only walkthrough of the main workflow; Windows High Contrast readable

## Documentation
- [ ] CHANGELOG, release notes, README, API, ARCHITECTURE updated
- [ ] User manual, admin guide, plugin SDK guide, troubleshooting, support matrix current
- [ ] Unmet criteria listed explicitly in the milestone report
