# Administrator guide

## Deployment

| Topic | Notes |
|---|---|
| Installer | `VAST-ETHER_<version>_x64-setup.exe` (NSIS). Silent install: `/S`; target folder: `/D=C:\Path` (last argument). Components can be preselected in the installer or deployed from the portable zip. |
| Portable | Unzip anywhere; no registry changes. |
| Prerequisites | Windows 10 1809+ or 11, x64. WebView2 Runtime (present on current Windows). Optional: Docker Desktop, WSL2, Hyper-V for dynamic analysis. |
| Code signing | Release builds are signed when `VE_SIGN_CMD` is set during `tooling/installer/windows/build-installer.sh`. It is called once per executable and once for the setup with the file as its last argument, e.g. a script that calls `signtool sign /fd sha256 /tr <tsa> /td sha256 /f cert.pfx`. Without it, binaries are unsigned. |
| Verification | Every release ships `SHA256SUMS`. |
| Offline | The product works fully offline. No account, licence server or telemetry. |

## Where data lives

| Data | Location (Windows) |
|---|---|
| Settings, themes, plugins, audit log, experiments, knowledge base, backups, crash reports | `%APPDATA%\io.vastether.desktop\` (the configuration directory; *Data & Privacy* shows the exact path and sizes) |
| Remote tokens | `secrets.json` in the configuration directory, DPAPI-encrypted for the user |
| Database key | `keys\databases.key` in the configuration directory, DPAPI-encrypted for the user |
| Application log | `%LOCALAPPDATA%\io.vastether.desktop\logs\desktop.log` |
| Projects | wherever users save their `.vether` files |

## Enterprise policy (`ve.policy/1`)

The policy is read at start-up from the first file found:
1. the path in `VE_POLICY_FILE`
2. **machine policy** `%ProgramData%\VAST ETHER\policy.json` (`/etc/vast-ether/policy.json` on Linux); make it writable by administrators only
3. user policy `policy.json` in the configuration directory

Behaviour:
- The first file found is used whole; policy is read-only in the application.
- Unknown fields are errors. **An invalid policy file locks the product down**: no plugins, no remotes, encrypted bundles without binaries, no update checks. The application then shows a warning instead of silently ignoring the restrictions.
- The policy in force is recorded in the audit log whenever it changes.

```json
{
  "schema": "ve.policy/1",
  "organization": "ACME Research",
  "plugins": {
    "enabled": true,
    "allow_untrusted": false,
    "grantable": [],
    "allowed_signers": ["3f2a9c1d0b7e4a55"],
    "require_os_sandbox": true,
    "windows_appcontainer": true
  },
  "remotes": {
    "enabled": true,
    "require_https": true,
    "allowed_hosts": ["lab-1.acme.example", "results.acme.example"],
    "allow_commands": false,
    "allow_publish": false
  },
  "data": {
    "require_bundle_encryption": true,
    "allow_binaries_in_bundles": false,
    "audit_retention_days": 365,
    "crash_retention_days": 30,
    "backup_retention_days": 14,
    "require_database_encryption": true
  },
  "sources": { "enabled": true, "allow_custom": false, "allowed_hosts": ["github.com"] },
  "updates": { "mode": "manual", "trusted_keys": ["<64 hex chars Ed25519 public key>"] },
  "crash_reports": "off",
  "audit": true
}
```

| Key | Effect |
|---|---|
| `plugins.enabled` | Plugins can be installed and run. |
| `plugins.allow_untrusted` | Unsigned packages, or packages signed by keys the user has not trusted, may be installed after confirmation. `false`: only trusted signers. |
| `plugins.grantable` | Sensitive permissions users may grant (`filesystem_read`, `network`). |
| `plugins.allowed_signers` | If set, only packages signed by these key ids install. |
| `plugins.require_os_sandbox` | Refuse to run plugins where the OS sandbox (network and file restrictions) is unavailable. |
| `plugins.windows_appcontainer` | Windows: run plugins in an AppContainer (no network unless granted, files limited to their folders). **Experimental**: test it with your plugins first; interpreter plugins need an interpreter installed for all users. |
| `remotes.*` | Remote workers and exchanges: allowed at all, HTTPS required (loopback excepted), host allow-list, command remotes (WSL/SSH), publishing results. |
| `data.require_bundle_encryption` / `allow_binaries_in_bundles` | Project bundle export rules. |
| `data.require_database_encryption` | The application databases stay encrypted; users cannot turn it off (see below). |
| `sources.enabled` / `allow_custom` / `allowed_hosts` | Extension sources: allowed at all, other sources than the native GitHub account `dotbinKing`, host allow-list for index URLs. Installed packages still pass the `plugins.*` rules. |
| `data.*_retention_days` | Applied at start-up: audit records (pruned with a verifiable checkpoint), crash reports, backups. `null` = keep. |
| `updates.mode` | `manual`: users may check a signed update manifest; `off`: never. |
| `updates.trusted_keys` | Release keys accepted for update manifests. |
| `crash_reports` | `user` (opt-in in Settings) or `off`. |
| `audit` | The audit log can only be turned off by policy. |

## Database encryption

`knowledge.db`, `states.db` and `experiments.db` are encrypted at rest by default (since 0.8.0-alpha.2).

- **Cipher:** SQLite3 Multiple Ciphers (vendored, see `vendor/README.md`), ChaCha20-Poly1305 with a per-page MAC. A file copied off the machine shows no readable content.
- **Key:** 256 random bits in `keys\databases.key`, protected with DPAPI for the Windows user (other platforms: file mode 0600). The key is never exported, and *Data & Privacy* refuses to delete it while databases depend on it.
- **Migration:** plain databases from earlier versions are encrypted in place on the first start. Turning encryption off in *Data & Privacy* decrypts them again. Both are recorded in the audit log (`data.encryption`).
- **Policy:** `data.require_database_encryption: true` keeps encryption on; users cannot turn it off. The locked-down policy sets it.
- **Exports** (`data.export`) contain plain SQLite copies, so any SQLite tool can read them. Treat export folders as sensitive.
- **Losing the key** (new Windows profile, restored machine without the user's DPAPI master key) makes these three databases unreadable. They hold derived data (knowledge graph, snapshots, experiment results) that can be rebuilt from projects. Back the key file up together with the profile, or export the data regularly.
- **Not covered:** projects (`.vether`) stay portable on purpose. Use encrypted bundles to share them, and BitLocker for the disk as a whole.

## Audit log

`audit.log` in the configuration directory: one JSON record per line (`seq`, `at`, `action`, `target`, `detail`), each with the SHA-256 of the previous record.

- *Data & Privacy* verifies the chain and shows where it breaks; export it there or with the `audit.export` command.
- Recorded actions:
  - `policy.loaded`
  - `plugin.install` / `update` / `remove` / `enable` / `disable` / `grant` / `trust` / `untrust` / `rollback`, each also as `*.rejected` where applicable
  - `remote.add` / `update` / `remove`
  - `exchange.publish` / `fetch`
  - `experiment.export` / `import`
  - `project.bundle_export` / `bundle_import` / `restore`
  - `data.export` / `delete`
  - `audit.export`
  - `settings.crash_reports`

## Updates

VAST ETHER never updates itself. An organisation can publish a signed update manifest:

```json
{"schema": "ve.update/1", "version": "0.9.0", "channel": "stable", "url": "https://…/setup.exe", "sha256": "…",
 "notes": "…", "published_at": "2027-01-15",
 "signature": {"key_id": "…", "public_key": "…", "signature": "<Ed25519 over the canonical fields>"}}
```

The `update.check` command (with a file path or an `https://` URL) verifies the signature against `updates.trusted_keys` and reports whether a newer version exists. Users then download the installer and compare its SHA-256.

## Hardening checklist

- [ ] Machine policy in place; ACL set to administrators: write, users: read.
- [ ] `plugins.allow_untrusted: false` and an internal signing key in `allowed_signers`.
- [ ] Remotes behind TLS (reverse proxy) with `require_https: true` and an `allowed_hosts` list.
- [ ] Bundle encryption required where samples are confidential.
- [ ] Docker/WSL/Hyper-V configured according to your malware-handling rules before enabling dynamic analysis.
- [ ] Release binaries signed with your certificate (`VE_SIGN_CMD`) if you redistribute them.
