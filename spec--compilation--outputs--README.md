> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/compilation/outputs/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compiler Outputs Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/bytecode/`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/bytecode) |
| **Last Verified** | `2026-12-03` |

## Summary

The compiler outputs subsystem defines every serialized binary, symbolic, textual, and metadata artifact produced at the end of the Solix compilation pipeline. Once the binder and optimizer finish validating and lowering a compilation unit, the emitter and API export phases materialize self-describing artifacts that decouple downstream compilation, static linking, runtime execution, and developer tooling from original `.slx` source files.

At the center of this subsystem is the [`.slxb` Bytecode Container Format](spec--compilation--outputs--slxb_format), a bounds-checked, little-endian binary format (`SLXB` v1.1) that packages static slot reservations, a deduplicating constant pool, class virtual and interface dispatch tables, compiled register-machine functions with `jit_mode` hints, package metadata, and embedded dependency interfaces. Every exported class, method, static variable, and compiler-synthesized helper inside an `.slxb` container follows the [Content-Addressed Symbol & External Name Schema](spec--compilation--outputs--slxb_symbols), which combines `::`-delimited package qualification with `@`-prefixed synthetic names and `<pkg>#<sha256_16>::` external relocation prefixes to prevent symbol collisions across package graphs.

> [!IMPORTANT]
> All `.slxb` container serialization, symbol mangling, disassembly, and `SLXAST01` metadata encoding routines execute under `#![forbid(unsafe_code)]`, ensuring that untrusted or corrupted binary inputs fail deterministically with structured `EmissionError` diagnostics rather than undefined memory access.

For library targets and multi-package builds, the compiler also embeds compact API declarations and pre-parsed syntax trees described in [`.slxast` Embedded Library API Metadata (`SLXAST01`)](spec--compilation--outputs--slxast_metadata), allowing downstream builds and IDE services to ingest public surfaces without re-lexing or re-parsing upstream source trees. For human inspection, debugging, and compiler verification, the disassembler renders any `BinaryProgram` into the structured [`.slxasm` Bytecode Disassembly Format](spec--compilation--outputs--slxasm_disassembly).

## Emitted Output Formats

| Format | Scope |
| :--- | :--- |
| [SLXB Container](spec--compilation--outputs--slxb_format) | `SLXB` v1.0/v1.1 binary sections, header flags, bounds-checked reader, and cached `content_sha256` |
| [SLXB Symbols](spec--compilation--outputs--slxb_symbols) | Package qualification, `@`-prefixed synthetic names, and `<pkg>#<sha256_16>::` external mangling |
| [SLXASM Disassembly](spec--compilation--outputs--slxasm_disassembly) | Human-readable VM assembly listing for headers, constant pools, VTables, and instructions |
| [SLXAST Metadata](spec--compilation--outputs--slxast_metadata) | Section 6 `ExportManifest` API headers and Section 7 `SLXAST01` indexed AST payloads |

---

## References

### Uses / Redirects To
- [`.slxb` Bytecode Container Format (`SLXB` v1.1)](spec--compilation--outputs--slxb_format) — Specifies the binary header, Sections 2–7 wire layout, bounds-checked deserialization, and single-pass SHA-256 computation for compiled `.slxb` files.
- [Content-Addressed Symbol & External Name Schema](spec--compilation--outputs--slxb_symbols) — Defines canonical `pkg::Symbol` qualification, `@`-prefixed synthetic names, and `<pkg>#<sha256_16>::` external symbol mangling rules.
- [`.slxasm` Bytecode Disassembly Format](spec--compilation--outputs--slxasm_disassembly) — Documents the human-readable text disassembly format emitted for `.slxb` containers, class tables, exception handlers, and instructions.
- [`.slxast` Embedded Library API Metadata (`SLXAST01`)](spec--compilation--outputs--slxast_metadata) — Specifies generated `api_header` declarations, private-dependency type erasure, and the `SLXAST01` indexed AST payload format.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation architecture index that routes to all compiler output specifications.
- [Runtime Binary Loader](spec--runtime--loader--binary_loader) — Consumes `.slxb` containers and validates their headers, sections, and checksums before VM execution.
- [Toolchain Info Command](spec--toolchain--commands--info) — Uses `BinaryProgram`, `.slxasm` disassembly, and `ExportManifest` metadata to inspect compiled artifacts from the CLI.
