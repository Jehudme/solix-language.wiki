> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/emitter/object_model.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Object Allocation, Fields & Dispatch Emission (`object_model.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/emitter/object_model.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Emits `AllocObject`, constructor chaining (`: super`), `GetField`/`SetField` (including `FLAG_WEAK`), `CallVirtual`, `CallInterface`, and typed array indexing opcodes.

## Emission Contract
* Emits `AllocObject`, constructor chaining (`: super`), `GetField`/`SetField` (including `FLAG_WEAK`), `CallVirtual`, `CallInterface`, and typed array indexing opcodes.

---

## References

### Uses / Redirects To
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Parent emitter group.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Serialized binary output.
- [Runtime VM ISA](spec--runtime--execution--isa) — Target VM instructions.

### Used By / Referenced From
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Parent emitter group.
