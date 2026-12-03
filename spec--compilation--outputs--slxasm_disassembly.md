> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/outputs/slxasm_disassembly.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `.slxasm` Bytecode Disassembly Format

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/emitter/disassembler.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Human-readable text disassembly rendering header flags, constant pools, class VTable layouts, function registers (`r0..`), exception ranges, and instruction mnemonics emitted by `emit_disassembly` or `solix info --disasm`.

## Format Contract
* Human-readable text disassembly rendering header flags, constant pools, class VTable layouts, function registers (`r0..`), exception ranges, and instruction mnemonics emitted by `emit_disassembly` or `solix info --disasm`.

---

## References

### Uses / Redirects To
- [Outputs Index](spec--compilation--outputs--README) — Parent outputs group.
- [Runtime VM ISA](spec--runtime--execution--isa) — Encoded bytecode instruction words.

### Used By / Referenced From
- [Outputs Index](spec--compilation--outputs--README) — Parent outputs group.
- [Runtime Binary Loader](spec--runtime--loader--binary_loader) — Consumes emitted formats.
