# Plugin SDK guide (`ve.plugin/1`)

Plugins add analysis to VAST ETHER. A plugin is a **separate program**, written in Rust, Python, Go, C# or anything else that reads stdin and writes stdout. For every call the host starts the plugin as its own process, sends one JSON request and reads one JSON reply. A crashing, hanging or misbehaving plugin cannot take VAST ETHER down with it.

| Piece | Where |
|---|---|
| Host: manifest, packages, signatures, registry, runner, conformance | `crates/ve-plugin` |
| Rust SDK | `crates/ve-plugin-sdk` |
| Reference plugins | `plugins/ve-plugin-reference` (Rust, byte entropy), `plugins/python-api-risk` (Python, no SDK); installed copies of the guide, template and Python example are in `plugin-sdk\` of the installation folder |
| Template | `plugins/template-rust` |
| Tools | `vether plugin keygen`, `vether plugin pack`, `vether plugin check`, `vether plugin inspect` |
| UI | **Plugins** panel (activity bar → plug icon) |

## 1. Quick start (Rust)

```sh
cp -r plugins/template-rust my-plugin && cd my-plugin
# edit plugin.toml (id, name, permissions) and src/main.rs
cargo build --release
cp target/release/my-ve-plugin.exe .        # next to plugin.toml
vether plugin check .                        # conformance suite
vether plugin keygen --out ~/my-key.json     # once; keep the file private
vether plugin pack . --out my-plugin-0.1.0.vplugin --key ~/my-key.json
```

Install the `.vplugin` in **Plugins → Install…**. During development you can also install the plugin directory itself; it is treated as unsigned.

```rust
use ve_plugin_sdk::{run, Output, PluginError, Request};

fn analyze(req: &Request) -> Result<Output, PluginError> {
    req.require("binary_read")?;                       // fails with permission_denied otherwise
    let f = req.function().ok_or_else(|| PluginError::invalid("no function"))?;
    let bytes = f.bytes().unwrap_or_default();
    let mut out = Output::default();
    out.metric("bytes", bytes.len() as f64)
       .annotate(f.address(), format!("{} is {} bytes long", f.name(), bytes.len()));
    if bytes.len() > 4096 {
        out.finding("Very large function", "info", Some(f.address()), "Consider splitting the review.");
    }
    Ok(out)
}

fn main() {
    // id, version and hooks must match plugin.toml.
    run("com.example.size", "0.1.0", &["function.analyze"], |_hook, req| analyze(req));
}
```

## 2. Manifest (`plugin.toml`)

```toml
[plugin]
id = "com.example.size"            # dotted lower-case segments, unique
name = "Function size"
version = "0.1.0"                  # semantic version of the plugin
api = "1.1"                        # plugin protocol it targets (major.minor)
host = ">=0.8.0"                   # optional: required VAST ETHER version
description = "What it does and what it needs."
publisher = "Example Ltd"
license = "Apache-2.0"
homepage = "https://example.com"
hooks = ["function.analyze"]       # see §4
permissions = ["binary_read"]      # see §3

[entry]                            # program to start, per platform
windows = ["my-plugin.exe"]        # first element: file in the package, or an interpreter on PATH
linux = ["my-plugin"]
any = ["python3", "plugin.py"]     # fallback for every platform

[limits]
timeout_ms = 10000                 # 1 … 120000 per call
memory_mb = 256                    # 16 … 4096

[contributes]                      # API 1.1, optional
workspaces = ["kernel"]            # unlocks a workspace (currently: kernel)

[[dependencies]]                   # API 1.1, optional, repeatable
id = "ve.module.kernel-linux"      # plugin or module id
kind = "module"                    # optional; plugin or module (looked up in both)
version = ">=1.0.0"                # semver requirement
optional = false                   # optional dependencies are offered, not forced
platforms = ["windows"]            # optional: only needed on these OSes
purpose = "Linux kernel images"    # shown in the install dialog
```

Unknown fields are rejected, so a typo cannot silently change the meaning of a manifest.

**Dependencies.** Installing from a source resolves `[[dependencies]]` first (depth ≤ 6), and the user confirms the whole plan — every package, its permissions and its signer — once. A module another installed plugin depends on cannot be removed. `plugin.list` / `module.list` report each dependency's state (`ok`, `missing`, `incompatible_version`, `disabled`).

**Signed updates.** A package installed with a signature is updated only by a package signed with the same key, unless the user explicitly allows a key change.

**Compatibility.** The host implements protocol **1.1**. A plugin is accepted if its `api` major equals 1 and its minor is at most 1 (1.0 plugins keep working). If it declares `host`, the requirement must match the VAST ETHER release, pre-release labels ignored. Every hook must be one the host offers, and there must be an entry for the current OS. Otherwise installation is refused with the reason, for example “needs plugin API 1.3; this host implements 1.0 (update VAST ETHER)”. A plugin that becomes incompatible after a host update stays installed but cannot run, and the panel says why.

## 3. Permissions

| Permission | The plugin receives | Granted |
|---|---|---|
| *(none)* | names, addresses, sizes, binary format, architecture, SHA-256 | always |
| `binary_read` | raw bytes: the function (≤ 1 MiB) or the whole binary (≤ 64 MiB) | with the install |
| `project_read` | disassembly, called functions and imports; for binaries, the function and import lists | with the install |
| `filesystem_read` | permission to read files outside its folder | **only if the user ticks it**, and only if policy allows it |
| `network` | permission to use the network | **only if the user ticks it**, and only if policy allows it |

The host only *sends* data the grants allow, and the request lists them (`granted`). Plugins must fail with `permission_denied` instead of guessing. `filesystem_read` and `network` are declarations the user consents to; see §8 for what the operating system does and does not enforce.

## 4. Protocol

One request on **stdin**, one reply on **stdout** (one line of JSON; earlier lines are ignored, stderr is kept for diagnostics). Exit code 0.

```json
{"schema": "ve.plugin/1", "method": "describe"}
→ {"ok": {"id": "com.example.size", "version": "0.1.0", "hooks": ["function.analyze"]}}

{"schema": "ve.plugin/1", "method": "invoke", "hook": "function.analyze",
 "granted": ["binary_read"], "host": "0.8.0-alpha.1", "input": { … }}
→ {"ok": { "annotations": [...], "findings": [...], "metrics": {...}, "summary": "..." }}
→ {"error": {"code": "permission_denied", "message": "…"}}
```

### Hooks

`function.analyze` input:
```json
{"binary": {"name": "a.exe", "format": "pe", "arch": "x86_64", "sha256": "…", "size": 123456},
 "function": {"name": "greet", "address": "0x1400014d4", "size": 57,
              "bytes_b64": "…", "bytes_address": "0x1400014d4",          // binary_read
              "instructions": [{"address": "0x…", "text": "push rbp"}],  // project_read (≤ 4000)
              "calls": ["printf", "strcpy"]}}                             // project_read
```

`binary.analyze` input:
```json
{"binary": {"name": "…", "format": "…", "arch": "…", "sha256": "…", "size": 123456, "bytes_b64": "…"},  // bytes: binary_read
 "functions": [{"name": "…", "address": "0x…", "size": 57}],   // project_read (≤ 20000)
 "imports": [{"library": "KERNEL32.dll", "name": "CreateFileW"}]}  // project_read
```

### Sessions (API 1.1)

Hooks in the session group (`debug.session`) run one long-lived process instead of one process per call. The host writes one JSON line per request and reads one line per reply:

```
→ {"schema": "ve.plugin/1", "method": "session.open", "hook": "debug.session", "granted": [...], "input": {...}}
← {"ok": {...}}                                  // the session is open
→ {"method": "session.call", "id": 1, "input": {"op": "regs"}}
← {"id": 1, "ok": {"registers": [...]}}
→ {"method": "session.close"}
```

The process is killed when the session is closed or the host exits. In Rust, `ve_plugin_sdk::serve(id, version, hooks, handler, open)` with a `SessionHandler` does the framing.

Kernel hooks (API 1.1): `kernel.command` (plugin; the extension's own operations), `kernel.platform` (module; one `op` per call, e.g. `identify`, `symbols`, `interfaces`, `crash.parse`) and `debug.session` (module; a debugger session).

### Output

| Field | Rules |
|---|---|
| `annotations` | `[{address: "0x…", kind: "comment", text}]`, text ≤ 4000 characters. Saved as project comments titled `plugin:<id>` if the user keeps “Save plugin comments” on. |
| `findings` | `[{title (1–200), severity: info\|low\|medium\|high, address?, detail?}]` |
| `metrics` | `{name: number \| null}`, where `null` means not measured |
| `summary` | string ≤ 8000 |
| `data` | object: structured results of your own (shown as JSON), e.g. `{"flags": [...]}` |

Other fields are rejected, and replies over 4 MiB are rejected.

### Errors

Reply with `{"error": {"code", "message"}}` for anything you detect: `invalid_input`, `permission_denied`, `unknown_hook`, `unknown_method`, or your own codes. These do **not** count as faults. Crashes, timeouts, unreadable replies and quota violations do. After **3 faults in a row** the plugin is disabled automatically; enabling it again resets the counter.

## 5. Packages and signatures

`.vplugin` = gzip-compressed JSON `ve.plugin-package/1`:

```json
{"schema": "ve.plugin-package/1", "manifest": "<plugin.toml text>",
 "files": [{"path": "my-plugin.exe", "sha256": "…", "mode": 493, "data_b64": "…"}],
 "digest": "<sha256 over manifest + sorted (path, sha256, mode)>",
 "signature": {"key_id": "…", "public_key": "<hex>", "signature": "<Ed25519 over the digest>"}}
```

On install the host checks:
- schema
- paths: relative, no `..`, no drive letters, no reserved Windows names, no symlinks
- every file hash and the digest
- the signature

Tampering with any byte, path or the manifest is detected.

**Trust.**
- A package signed by a key in **Trusted publisher keys** installs directly.
- An unsigned package, or one signed by an unknown key, needs an explicit confirmation for that install. Policy can forbid such packages altogether, or allow only listed signers.
- Distribute your public key (`vether plugin keygen` prints it) so users can trust it.

**Updates.**
- Installing a newer version updates the plugin. Enabled state and grants carry over; new sensitive permissions are not granted automatically.
- The previous version is kept for **Back to x.y.z** (rollback).
- Installing the same version again or an older one is refused unless explicitly allowed.

## 6. Limits and isolation

| Quota | Enforcement |
|---|---|
| Time | The process is killed at `timeout_ms`. |
| Memory | `memory_mb` through the `vether plugin-sandbox` launcher: a Job Object with a per-process memory limit and kill-on-close on Windows, `RLIMIT_DATA` with `exec` on Linux. |
| Output | 4 MiB per reply |
| Input | ≤ 96 MiB per request |
| Environment | cleared except `PATH`, `SystemRoot`, `COMSPEC`, `PATHEXT`, `LANG`; `TEMP`/`TMP`/`HOME` point to the plugin's own data folder, which is also the working directory |
| Network (OS) | Linux: without `network` the plugin runs in its own network namespace (no interfaces besides a down loopback), or, where user namespaces are disabled, with Landlock TCP rules (kernel ≥ 6.7; UDP not covered). Windows: no network inside the AppContainer unless `network` is granted (experimental, opt-in by policy). |
| Files (OS) | Linux (Landlock, kernel ≥ 5.13): without `filesystem_read` the plugin can read and execute only its own folder, system locations (`/usr`, `/lib*`, `/etc`, …) and the interpreter's folder, and write only its data folder; with it, it can read everything but still write only its data folder. Windows AppContainer: its own folder and data folder plus locations open to all application packages; with `filesystem_read` the AppContainer is not used. |
| Faults | auto-disable after 3 in a row |

## 7. Conformance suite

`vether plugin check <dir>`, or the `plugin.check` command, runs these checks:
- the package builds and verifies
- the manifest is valid and compatible
- `describe` matches the manifest (id, version, hooks)
- every hook returns valid output on a sample input within its limits
- an unknown method and an unknown hook are answered with an error, not a crash
- a call without permissions returns `permission_denied` or valid output
- malformed input is handled without crashing or hanging

All three bundled plugins (Rust reference, Python reference, template) pass. Run the suite in CI before publishing.

## 8. Security notes for plugin users and administrators

- **What a native plugin can do.** It is a program running with your user account, with time, memory and output limits, a cleared environment and its own folder.
  - **Linux**: the operating system enforces the `network` and `filesystem_read` permissions (network namespace, Landlock).
  - **Windows**: this happens only when the administrator enables the experimental AppContainer mode (`plugins.windows_appcontainer: true`). By default, a malicious native plugin on Windows could still read your files or use the network.
- **Checking what applies.** The Plugins panel shows what the OS sandbox achieves on this computer. Policy `plugins.require_os_sandbox: true` refuses to run plugins where it is unavailable.
- **What that means in practice.** Install only plugins you trust, and prefer signed packages from known publishers. In managed environments, set `plugins.allow_untrusted: false` and `allowed_signers`.
- **AppContainer and interpreters.** Interpreter-based plugins (Python and the like) need the interpreter in a location readable by application packages (for example installed for all users under `Program Files`).
- **What is recorded.** The audit log records every install, update, rejection, enable/disable, grant, rollback and key change.

## 9. Modules, visual plugins and other languages

**Modules** (`kind = "module"` in `[plugin]`) extend the core instead of adding
functions on top. They use the same packages, signatures, quotas and sandbox,
and are listed under *Modules & Plugins → Modules*. Package them as
`.vmodule` (same format as `.vplugin`).

- Module hook **`format.load`** teaches VAST ETHER a file format. Input:
  `{"file": {"name", "size", "bytes_b64"}}`. Output `{"recognized": false}`, or
  `{"recognized": true, "binary": {...}}` with:
  - `format_name`, `arch` (`x86_64`, `x86`, `aarch64`, `arm`), `bitness`,
    `endianness`, `image_base`, `entry`, `kind` (`executable` / `library`);
  - `sections` `[{name, va, size, file_offset?, file_size?, perms: "r-x", kind: code|data|rodata|bss|metadata|other}]`;
  - `symbols` `[{name, address, size?, kind: function|data}]`;
  - `imports` `[{library?, name?, ordinal?, slot?}]`;
  - `exports` `[{name, address}]`.

  Addresses may be numbers or `0x…` strings. The host checks every range
  against the file. Format modules are asked only for files that are not PE
  or ELF, in the order they were installed.
- Reference modules ship with VAST ETHER: **Mach-O** (`ve.module.macho`) and
  **raw code / shellcode** (`ve.module.shellcode`, files `.sc`, `.shellcode`,
  `.bin`, `.raw`, base address in the name as `@0x400000`). Their sources are
  in `modules/ve-module-formats/`.

**Visual plugins** add themes and need no program:

```toml
[plugin]
id = "my.themes"
name = "My themes"
version = "1.0.0"
api = "1.0"
description = "Two dark themes."
hooks = []

[contributes]
themes = ["themes/one.json", "themes/two.json"]
```

The themes (`vast-ether.theme/1`) appear in *Settings → Appearance* while the
plugin is switched on. Themes may use translucent colours (`#rrggbbaa`), the
glass blur `effect.blur` (0–40px), the signal strength `effect.glow` (0–1) and
the background lights `color.bg.aura1` / `color.bg.aura2` / `color.bg.aura3`.
Example: `plugins/ve-theme-pack/`.

**Animated themes (plugin API 1.2).** A theme can switch on a background that
VAST ETHER draws itself behind the panels; the theme only chooses it, so it
stays data. The backgrounds move on their own: they do not react to the mouse
pointer (1.0.1+), and nothing happens on clicks:

| token | values |
|---|---|
| `effect.ambient` | `none`, `nebula`, `flames`, `fog`; GPU shaders `plasma` (flowing dark matter with energy veins), `hellfire` (flowing lava in black crust, heat from below, rising sparks and ash) and `matrix` (1.0.1+: a slow fall down an endless shaft of fine green code); scene `crow` (grey dusk, bare trees in fog, a crow that now and then opens its eyes or leans forward, falling black feathers) |
| `effect.particles` | `none`, `sparks`, `embers`, `feathers`, `dust`, `ash` (behind the panels) |
| `effect.border` | `none`, `glow` (breathing panel borders), `flow` (a band of light runs around every panel), `rain` (1.0.1+: streams of light fall down the panel edges, the side bar and the title and status bars) |
| `effect.density` | 0–1 |
| `effect.speed` | 0–2 |
| `effect.backdrop` | blur of the background behind the panels, 0–40px (default 9px) |
| `effect.window` | `none`, `acrylic`, `mica`: the window itself becomes transparent and Windows blurs the desktop behind it (Windows 10 1809+ / Windows 11; elsewhere ignored) |
| `color.effect.1` … `color.effect.3` | colours of the effects |
| `effect.pointer` | accepted for older themes; no effect |

Use translucent surfaces (`color.bg.surface` with alpha) so the background
shows through. Users can switch the animation off; with reduced motion it
stands still. Examples: `plugins/ve-theme-anti-matter/`,
`plugins/ve-theme-bytes-from-hell/`, `plugins/ve-theme-gray-crow/`,
`plugins/ve-theme-crystal-clear/` (`api = "1.2"`, so older versions of VAST
ETHER ask for an update instead of ignoring the effects). A theme may also
carry a one-line `description`.

**Any language.** The entry can start an interpreter: `["python3",
"plugin.py"]`, `["node", "plugin.js"]`, … The plugin is offered once the
interpreter is on `PATH`. Until then it is listed as "cannot run on this
computer" with the reason. Templates: `plugins/python-api-risk` (Python, no
SDK), `plugins/template-rust`.

**Publishing.** See [EXTENSION_SOURCES.md](EXTENSION_SOURCES.md):
`vether plugin index <folder>` writes the `index.json` for a GitHub repository
`<account>/vast-ether-extensions`.

## 10. Writing a plugin without the SDK

See `plugins/python-api-risk/plugin.py`: about 80 lines with no dependencies. Read stdin, dispatch on `method`, write one JSON line.
