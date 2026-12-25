# Third-Party Licenses

Audit of 23 Nov 2026 (`cargo metadata`, `pnpm licenses list --prod`). The Rust dependency tree contains no GPL/AGPL obligations.

## Rust (468 crates, including Tauri)

| Licence | Count |
|---|---|
| MIT OR Apache-2.0 (including spelling variants) | 267 |
| MIT | 117 |
| Unicode-3.0 | 18 |
| Zlib OR Apache-2.0 OR MIT | 19 |
| Unlicense OR MIT | 14 |
| MPL-2.0 | 7 (among them HTML/CSS parsers in the Tauri tree; file-level copyleft, used unmodified) |
| Apache-2.0 WITH LLVM-exception OR … | 3 |
| BSD-3-Clause (and combinations) | 4 |
| Zlib | 2 |

Key components: `iced-x86` (MIT), `object` (MIT/Apache-2.0), `rusqlite` with bundled SQLite (MIT / public domain), built from the SQLite3 Multiple Ciphers 2.7.1 amalgamation (MIT; vendored in `vendor/libsqlite3-sys`), `flate2`/`miniz_oxide` (MIT/Apache-2.0/Zlib), `tauri` (MIT/Apache-2.0), `serde`, `tracing`, `clap`, `sha2`, `uuid`, `semver`, `time`, `toml`.

## JavaScript (production dependencies)

| Licence | Packages |
|---|---|
| MIT | 18 (React, React Flow, FlexLayout, zustand, Tauri API, …) |
| ISC | 9 (including lucide-react) |
| MIT OR Apache-2.0 / Apache-2.0 OR MIT | 2 |
| BSD-3-Clause | 1 |
| OFL-1.1 | 2 (Inter, JetBrains Mono — bundled fonts) |
| EPL-2.0 OR GPL-3.0-or-later | 1 (`elkjs`, used under EPL-2.0, unmodified; source: https://github.com/kieler/elkjs) |

## Redistributed with the Windows installer

| Component | Licence | Notes |
|---|---|---|
| Z3 theorem prover (`solver/libz3.dll`) | MIT, Copyright (c) Microsoft Corporation | Taken unmodified from the official `z3-solver` wheel; licence text in `solver/LICENSE-Z3.txt` |
| `solver/z3.exe` | same licence as VAST ETHER | Small SMT-LIB2 front-end over `libz3.dll` (`tooling/installer/windows/z3-shim.c`) |
| Microsoft Visual C++ runtime (`solver/msvcp140*.dll`, `vcruntime140*.dll`, `vcomp140.dll`) | Microsoft Visual C++ Redistributable terms | Shipped with the Z3 wheel; required by `libz3.dll` |
| `machine/vast-ether-machine.exe` and its firmware | GNU GPL version 2; linked: GLib (LGPL 2.1+), PCRE2 (BSD), libffi, pixman (MIT), zlib, SDL2 (zlib) | QEMU 9.2.4 changed for VAST ETHER, a separate program; changes, licence texts and source addresses in `machine/licences/`, build in `tooling/machine/` |
| `machine/wimlib-imagex.exe`, `libwim-15.dll` | GNU GPL version 3 or later | wimlib 1.14 by Eric Biggers, unmodified, a separate program; source https://wimlib.net |
| `WebView2Loader.dll` | Microsoft WebView2 SDK licence (BSD-style, redistributable) | Loader for the system Microsoft Edge WebView2 Runtime |
| NSIS installer runtime | zlib/libpng licence | Installer only |

Before a commercial distribution, collect the full licence texts and NOTICE files automatically (for example with `cargo about` and `pnpm licenses`).

## MITRE ATT&CK

`crates/ve-capa/data/attack.tsv` holds the numbers, names, tactics and platforms of MITRE ATT&CK Enterprise 20.2.
© 2026 The MITRE Corporation. This work is reproduced and distributed with the permission of The MITRE Corporation.
MITRE ATT&CK and ATT&CK are registered trademarks of The MITRE Corporation. Terms: https://attack.mitre.org/resources/legal-and-branding/terms-of-use/
