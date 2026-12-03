> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/value_model.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Runtime `Value` Representation

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/value/model.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
64-bit tagged value union (`I32`, `I64`, `U64`, `F64`, `Bool`, `Char`, `Null`, `FnPtr(id)`, `Ref(heap_addr)`) enforcing strict integer conversions (`i64` range checks) and ARC reference identification.

## Runtime Semantics
* 64-bit tagged value union (`I32`, `I64`, `U64`, `F64`, `Bool`, `Char`, `Null`, `FnPtr(id)`, `Ref(heap_addr)`) enforcing strict integer conversions (`i64` range checks) and ARC reference identification.

---

## References

### Uses / Redirects To
- [Execution Index](spec--runtime--execution--README) — Parent execution subsystem.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Traps raised on invalid execution state.

### Used By / Referenced From
- [Execution Index](spec--runtime--execution--README) — Parent execution group.
