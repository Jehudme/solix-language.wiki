> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/memory/object_layout.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 8-Byte `BlockHeader` & Object Memory Layout

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/memory/layout.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Every heap allocation is 8-byte aligned (`ALIGNMENT = 8`) with an 8-byte `BlockHeader` (`HEADER_SIZE = 8`) encoding 26-bit refcount (`MAX_REF_COUNT = 0x03FF_FFFF` immortal sentinel), `GcColor`, `BlockTag` (`Object`, `ArrayRef`, `String`, `Closure`, `Tuple`), and generation counters for `weak` validation.

## Memory Contract
* Every heap allocation is 8-byte aligned (`ALIGNMENT = 8`) with an 8-byte `BlockHeader` (`HEADER_SIZE = 8`) encoding 26-bit refcount (`MAX_REF_COUNT = 0x03FF_FFFF` immortal sentinel), `GcColor`, `BlockTag` (`Object`, `ArrayRef`, `String`, `Closure`, `Tuple`), and generation counters for `weak` validation.

---

## References

### Uses / Redirects To
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Memory & unwinding traps.

### Used By / Referenced From
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
