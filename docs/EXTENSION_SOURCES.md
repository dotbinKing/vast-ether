# Extension sources: publishing modules and plugins

VAST ETHER installs its core functions only. Optional **modules** (binary
formats) and **plugins** (further functions,
workspaces and looks) come from *sources* and are chosen in
*Modules & Plugins → Get extensions*.

- The **native source** is the GitHub account **`dotbinKing`** of the VAST
  ETHER author. It is always listed and can be switched off, not removed.
- Users add further sources in *Modules & Plugins → Sources*: another GitHub
  account, or an index at an `https://` address or in a local folder (offline
  mirror).
- Sources are read only when the user clicks **Refresh sources** or installs.
  The only other time VAST ETHER goes online is the update check at start,
  which can be switched off.
- Users tick several extensions and install them with one confirmation. New
  installations start **switched off**; *Activate* switches an extension on,
  together with the installed modules it needs.

## Publishing on GitHub (recommended: one index repository)

1. Create the repository **`<account>/vast-ether-extensions`** (for the native
   source: `dotbinKing/vast-ether-extensions`).
2. Build the packages:
   ```
   vether plugin pack path/to/plugin --out dist/my.plugin-1.0.0.vplugin
   vether plugin pack path/to/module --out dist/my.module-1.0.0.vmodule
   ```
   Sign them with `--key keys.json` (from `vether plugin keygen`) so users can
   trust your publisher key.
3. Optional: put a description next to each package as `<plugin id>.md`; its
   first paragraph becomes the description in VAST ETHER, the first part is
   shown as details.
4. Write the index:
   ```
   vether plugin index dist --base-url https://github.com/<account>/vast-ether-extensions/raw/main
   ```
   This writes `dist/index.json` with id, name, version, description,
   category, platforms, download URL, size and **SHA-256** of every package.
   Packages may lie in folders (`plugins/`, `modules/`, `themes/`); the index
   keeps the paths.
5. Commit the contents of `dist/` (packages, `.md` files, `index.json`) to the
   repository root and push.

VAST ETHER reads
`https://raw.githubusercontent.com/<account>/vast-ether-extensions/HEAD/index.json`.

## Alternative: one repository per extension

Without an index repository, VAST ETHER lists the account's repositories
tagged with the topic **`vast-ether-plugin`** or **`vast-ether-module`**:

- the package is the newest release's asset ending in `.vplugin` /
  `.vmodule`;
- a release asset `<package name>.sha256` (hex digest) is checked if present;
- the description comes from the repository description and the README.

This uses GitHub's API without a login (60 requests per hour), so it is slower
and less reliable than the index.

## Index format (`ve.extension-index/1`)

```json
{
  "schema": "ve.extension-index/1",
  "extensions": [
    {
      "kind": "plugin",
      "id": "ve.plugin.ctf",
      "name": "CTF helper",
      "version": "1.0.0",
      "description": "Finds flags …",
      "category": "ctf",
      "tags": ["ctf", "flags"],
      "publisher": "Marlon Ciesielski",
      "download": "https://github.com/dotbinKing/vast-ether-extensions/raw/main/plugins/ve.plugin.ctf-1.0.0.vplugin",
      "sha256": "…",
      "size": 123456,
      "readme": "https://github.com/dotbinKing/vast-ether-extensions/raw/main/plugins/ve.plugin.ctf.md",
      "platforms": ["windows", "linux"],
      "dependencies": [
        { "id": "ve.module.shellcode", "kind": "module", "version": ">=1.0.0", "optional": true, "purpose": "Raw machine code" }
      ]
    }
  ]
}
```

- `kind`: `plugin` or `module`.
- `download`: `https://` only for online indexes. In a local index it is a path
  relative to the index folder (it must stay inside it).
- `sha256`: checked after the download. A mismatch stops the installation.
- `dependencies`: copied from the package's `[[dependencies]]` by
  `vether plugin index` (VAST ETHER 1.0.0-beta.3 or newer). The catalog shows
  them as *installs with* / *used by*; installing resolves them from the same
  source.
- Categories in use: `analysis`, `functional`, `visual`, `format`,
  `ctf`, `language`.

## What happens on install

1. The plan: the chosen extensions and every package they need on this
   platform, with permissions and signers, confirmed once.
2. Download (at most 64 MiB each), then the SHA-256 check.
3. The package's own checks: file hashes, digest, Ed25519 signature,
   compatibility with this version, and an entry program for this platform.
4. Trust:
   - Packages from the native source install without the "unsigned" question.
   - Other sources ask once, unless the package is signed by a trusted key.
   - Organisation policy (`plugins.allowed_signers`, `sources.*`) applies.
5. Plugins ask for sensitive permissions (`filesystem_read`, `network`) as
   usual. Modules and plugins run out of process, inside the OS sandbox.
6. New installations start switched off (`enable: true` on `source.install`
   switches them on); an update keeps the state of the installed version.

## Policy

```json
"sources": { "enabled": true, "allow_custom": true, "allowed_hosts": ["github.com"] }
```

- `enabled: false` turns sources off.
- `allow_custom: false` keeps only the native source.
- `allowed_hosts` limits index URLs to the listed hosts.

The locked-down policy turns sources off.
