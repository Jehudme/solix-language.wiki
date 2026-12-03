> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/objects_and_vtables.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Object VTables & Interface ITables

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/objects/vtable.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Relocated runtime dispatch tables resolving `CallVirtual`, `CallVirtualDirect`, `CallInterface`, and dynamic `instanceof` / downcast (`R0006`) checks.

## Runtime Semantics
* Relocated runtime dispatch tables resolving `CallVirtual`, `CallVirtualDirect`, `CallInterface`, and dynamic `instanceof` / downcast (`R0006`) checks.

---

## References

### Uses / Redirects To
- [Execution Index](spec--runtime--execution--README) — Parent execution subsystem.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Traps raised on invalid execution state.

### Used By / Referenced From
- [Execution Index](spec--runtime--execution--README) — Parent execution group.
- [Interface Declaration](spec--language--statements--declarations--interface) — Itable dispatch target.
