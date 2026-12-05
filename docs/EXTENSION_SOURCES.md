# Extension sources: publishing modules and plugins

VAST ETHER installs **modules** (core functions such as binary formats) and
**plugins** (further functions and looks) with one click from *sources*.

- The **native source** is the GitHub account **`dotbinKing`** of the VAST
  ETHER author. It is always listed and can be switched off, not removed.
- Users add further sources in *Modules & Plugins → Sources*: another GitHub
  account, or an index at an `https://` address or in a local folder (offline
  mirror).
- Sources are read only when the user clicks **Refresh** or **Install**. VAST
  ETHER never goes online in the background.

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
      "download": "https://github.com/dotbinKing/vast-ether-extensions/raw/main/ve.plugin.ctf-1.0.0.vplugin",
      "sha256": "…",
      "size": 123456,
      "readme": "https://github.com/dotbinKing/vast-ether-extensions/raw/main/ve.plugin.ctf.md",
      "platforms": ["windows", "linux"]
    }
  ]
}
```

- `kind`: `plugin` or `module`.
- `download`: `https://` only for online indexes. In a local index it is a path
  relative to the index folder (it must stay inside it).
- `sha256`: checked after the download. A mismatch stops the installation.
- Categories in use: `functional`, `visual`, `format`, `ctf`, `language`.

## What happens on install

1. Download (at most 64 MiB), then the SHA-256 check.
2. The package's own checks: file hashes, digest, Ed25519 signature,
   compatibility with this version, and an entry program for this platform.
3. Trust:
   - Packages from the native source install without the "unsigned" question.
   - Other sources ask once, unless the package is signed by a trusted key.
   - Organisation policy (`plugins.allowed_signers`, `sources.*`) applies.
4. Plugins ask for sensitive permissions (`filesystem_read`, `network`) as
   usual. Modules and plugins run out of process, inside the OS sandbox.

## Policy

```json
"sources": { "enabled": true, "allow_custom": true, "allowed_hosts": ["github.com"] }
```

- `enabled: false` turns sources off.
- `allow_custom: false` keeps only the native source.
- `allowed_hosts` limits index URLs to the listed hosts.

The locked-down policy turns sources off.
