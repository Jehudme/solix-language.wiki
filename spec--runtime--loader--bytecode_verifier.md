> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/loader/bytecode_verifier.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Pre-Execution Bytecode Verifier

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/verifier.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Audits every `CompiledFunction` prior to execution: valid opcode bytes, register indices `< num_registers`, call window bounds, jump PC targets within instruction slice, static slot bounds, constant pool bounds, and exception handler ranges (`R0009`–`R0012`).

## Loader Contract
* Audits every `CompiledFunction` prior to execution: valid opcode bytes, register indices `< num_registers`, call window bounds, jump PC targets within instruction slice, static slot bounds, constant pool bounds, and exception handler ranges (`R0009`–`R0012`).

---

## References

### Uses / Redirects To
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0008`, `R0013`, `R0020`, `R0023`–`R0025`.

### Used By / Referenced From
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
