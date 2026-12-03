> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/outputs/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compiler Outputs Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/bytecode/`](../../../../../crates/solix-common/src/bytecode/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies every serialized binary and textual artifact emitted by the Solix compiler.

## Emitted Output Formats

| Format | Scope |
| :--- | :--- |
| [SLXB Container](spec--compilation--outputs--slxb_format) | `SLXB` v1.1 sections, flags & cached SHA-256 |
| [SLXB Symbols](spec--compilation--outputs--slxb_symbols) | Package qualification, `@` synthetics & SHA-256 external names |
| [SLXASM Disassembly](spec--compilation--outputs--slxasm_disassembly) | Structured VM assembly dump format |
| [SLXAST Metadata](spec--compilation--outputs--slxast_metadata) | `ExportManifest` & `SLXAST01` exported AST |

---

## References

### Uses / Redirects To
- [`.slxb` Bytecode Container Format (`SLXB` v1.1)](spec--compilation--outputs--slxb_format) — Fixed header (`b"SLXB"`, major `1`, minor `1`, `FLAG_KIND_LIBRARY = 1 << 0`, `FLAG_HAS_EXP
- [Content-Addressed Symbol & External Name Schema](spec--compilation--outputs--slxb_symbols) — Canonical `pkg::Symbol`, `@`-prefixed synthetic names (`@ctor`, `@dtor`, `@init`, `@lambda
- [`.slxasm` Bytecode Disassembly Format](spec--compilation--outputs--slxasm_disassembly) — Human-readable text disassembly rendering header flags, constant pools, class VTable layou
- [`.slxast` Embedded Library API Metadata (`SLXAST01`)](spec--compilation--outputs--slxast_metadata) — Serialized Section 6 `ExportManifest` + Section 7 `ProgramAst` enabling downstream package

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain.
- [Runtime Binary Loader](spec--runtime--loader--binary_loader) — Deserializes `.slxb` containers.
- [Toolchain Info Command](spec--toolchain--commands--info) — Inspects containers, disassembly & APIs.
