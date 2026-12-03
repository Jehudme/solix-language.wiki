> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/memory/deallocator.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Segregated Free-List Deallocator & Leak Audit

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/memory/deallocator.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Reclaims freed blocks immediately into size-segregated free lists with three-way neighbor coalescing and verifies zero leaked dynamic allocations on VM shutdown (`R0019` under strict audit).

## Memory Contract
* Reclaims freed blocks immediately into size-segregated free lists with three-way neighbor coalescing and verifies zero leaked dynamic allocations on VM shutdown (`R0019` under strict audit).

---

## References

### Uses / Redirects To
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Memory & unwinding traps.

### Used By / Referenced From
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
