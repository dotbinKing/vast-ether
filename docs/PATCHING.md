# Binary patching

Crates: `ve-patch` (logic), `ve-decoder-x86::asm` (assembler), `ve-services::patching` (commands). UI: patch dialog (context menu, `Ctrl+E`, hex double-click, palette) and the Patches panel.

## Model

- The **original input is immutable.** The project stores it (or its hash when not embedded) exactly as imported; integrity checks keep working.
- A **patch** is a user request (kind + parameters, kept for provenance) compiled into low-level operations: `replace {offset, bytes, original}` or `append {bytes}`.
- Patches form an ordered list per binary. The **working copy** is the original with all enabled patches replayed in order. After every change the working copy is loaded again, so disassembly, hex, PE headers, strings, imports and sections show the modified binary.
- The analysis records which patch state it was computed on. When the bytes change, the binary is marked **analysis stale** (status bar, Patches panel); "Re-analyse" brings the analysis in line with the patched code.
- Every change is reversible: disable/enable or revert patches. A change that would break a later patch (for example removing a section that later code was assembled into) is refused with an explanation.

## Modification kinds

| Kind | Parameters | Effect |
|---|---|---|
| `bytes` | `address` or `offset`, `hex` | overwrite raw bytes anywhere in the file (code, data, headers, overlay) |
| `assemble` | `address`, `text`, `pad_nops = true` | assemble x86-64 instructions (Intel syntax, `;` or new lines); shorter code is padded with NOPs up to the next original instruction boundary |
| `nop` | `address`, `count = 1` | replace whole instructions with recommended multi-byte NOPs |
| `invert_branch` | `address` | flip the condition of a `jcc` (short or near), target unchanged |
| `fill` | `address` or `offset`, `length`, `byte` | e.g. `0xcc` breakpoints, zeroing |
| `string` | `address` or `offset`, `text`, `encoding` (`ascii`, `utf8`, `utf16le`), `terminate = true`, `allow_grow = false` | writing past an existing string requires `allow_grow` |
| `integer` | `address` or `offset`, `value` (decimal, hex, negative), `size` 1/2/4/8 | little-endian integers and pointers, range-checked |
| `pe_field` | `field`, `value` | header fields (`coff.*`, `optional.*`, `data_directory.<NAME>.rva/size`, `section:<name>.<field>`); flag fields accept edits such as `-DYNAMIC_BASE,+NX_COMPAT` |
| `append` | `hex` | append data at the end of the file |
| `add_section` | `name`, `size`, `characteristics` (`rx`, `rw`, `r`, `rwx` or hex), `hex?` | new PE section: header in the section-table slack, aligned data at the end of the file, `NumberOfSections` and `SizeOfImage` updated (code caves) |

Locations given as a VA must be file-backed for the full length (zero-fill and unmapped memory are rejected); offsets must lie inside the file. Inserting bytes in the middle of a file (shifting everything after it) is not offered: it would invalidate every offset and RVA in the image.

### Warnings (shown in the preview)

Patching outside every section (headers, overlay), crossing a section end, starting inside an instruction known to the analysis, writing to non-executable memory with `assemble`, padding and the number of replaced instructions, disabling ASLR/DEP/CFG through a header edit, W+X sections, invalidating an Authenticode signature, patches that change nothing.

## Assembler

Intel syntax as shown in the listing: `mov rax, qword ptr [rbp-0x18]`, `lea rcx, [rip+0x2e4c]`, `call 0x140001500`, `jne short 0x1400010c8`, `lock cmpxchg dword ptr [rdi], ecx`, `rep movsb`, `fld st, tbyte ptr [rcx]`. Numbers in `0x…`, `…h`, binary or decimal; `short`/`near` constrain branch length; symbols resolve to labels, functions, exports and symbols; `dll!import` (e.g. `user32.dll!MessageBoxW`) resolves to the import slot, so `call user32.dll!MessageBoxW` becomes `call qword ptr [rip+…]`.

Every iced-x86 encoding of the mnemonic is tried; an encoding is accepted only if decoding it yields the same instruction text again, and the shortest wins (deterministic tie-break). Nothing is guessed: if no encoding round-trips, assembly fails with a message. Verified by disassembling all 9,725 instructions of the fixture binaries, re-assembling the text at the same address and comparing (100 % round trip), and by fuzzing (6.39 million runs after fixing one finding).

## Export

`patch.export` writes the working copy to a **new** file (atomic: temporary file + rename). It refuses the original input path and the project file, and refuses an existing file unless `overwrite` is set. For PE images the header checksum is recomputed when the original had a non-zero checksum (`update_checksum` overrides). The report lists size, SHA-256 of the result and of the original, patch count, changed and appended bytes and the checksum change. The export is logged in the project history. VAST ETHER never executes the exported file.

## Persistence

Schema 3 adds the `patches` table (`patch_id, binary_id, seq, kind, description, params, ops, enabled, created_at, va`), covered by the content digest. Opening a project replays the patches onto the original; if replay fails (e.g. the input is not embedded and was changed), the project still opens with a warning.
