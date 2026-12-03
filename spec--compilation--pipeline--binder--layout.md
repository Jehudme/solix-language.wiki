> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/binder/layout.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Object Field & VTable Layout Computation (`layout.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/binder/layout.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Computes inherited class field offsets, ARC reference bitmasks (`reference_fields`), `vtable` slot assignments, and `itable` interface dispatch mappings inside `ClassLayout`.

## Semantic Contract
* Computes inherited class field offsets, ARC reference bitmasks (`reference_fields`), `vtable` slot assignments, and `itable` interface dispatch mappings inside `ClassLayout`.

---

## References

### Uses / Redirects To
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic failure codes.

### Used By / Referenced From
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
- [Class Declaration](spec--language--statements--declarations--class) — Class layout consumer.
