> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/outputs/slxb_format.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `.slxb` Bytecode Container Format (`SLXB` v1.1)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-common/src/bytecode/binary.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Fixed header (`b"SLXB"`, major `1`, minor `1`, `FLAG_KIND_LIBRARY = 1 << 0`, `FLAG_HAS_EXPORT_AST = 1 << 1`) followed by Sections 2–7 (static symbols, constant pool, classes, functions w/ `jit_mode`, `ExportManifest`, and optional `ProgramAst`), checked arithmetic & cached single-pass `content_sha256`.

## Format Contract
* Fixed header (`b"SLXB"`, major `1`, minor `1`, `FLAG_KIND_LIBRARY = 1 << 0`, `FLAG_HAS_EXPORT_AST = 1 << 1`) followed by Sections 2–7 (static symbols, constant pool, classes, functions w/ `jit_mode`, `ExportManifest`, and optional `ProgramAst`), checked arithmetic & cached single-pass `content_sha256`.

---

## References

### Uses / Redirects To
- [Outputs Index](spec--compilation--outputs--README) — Parent outputs group.
- [Runtime VM ISA](spec--runtime--execution--isa) — Encoded bytecode instruction words.

### Used By / Referenced From
- [Outputs Index](spec--compilation--outputs--README) — Parent outputs group.
- [Runtime Binary Loader](spec--runtime--loader--binary_loader) — Consumes emitted formats.
