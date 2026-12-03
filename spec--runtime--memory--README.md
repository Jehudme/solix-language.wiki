> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/memory/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Memory & ARC Management Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/memory/`](../../../../../crates/solix-runtime/src/memory/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies `VirtualHeap` storage, 8-byte object headers, deterministic ARC, segregated free-list reclamation, synchronous cycle collection, and exception unwinding.

## Memory Components

| Component | Purpose |
| :--- | :--- |
| [Virtual Heap](spec--runtime--memory--virtual_heap) | Partitioned static + dynamic heap buffer (`R0001`) |
| [Object Layout](spec--runtime--memory--object_layout) | 8B `BlockHeader`, `MAX_REF_COUNT`, `BlockTag` & generations |
| [Deterministic ARC](spec--runtime--memory--arc) | Immediate refcounting, `~ClassName()` RAII & `weak` fields |
| [Free-List Deallocator](spec--runtime--memory--deallocator) | Immediate block coalescing & shutdown leak checks |
| [Cycle Collector](spec--runtime--memory--cycle_collector) | Bounded Bacon-Rajan synchronous cycle reclamation |
| [Exception Unwinding](spec--runtime--memory--unwinding) | Stack unwinding, `finally` preservation & ARC drops |

---

## References

### Uses / Redirects To
- [Virtual Heap (`VirtualHeap`)](spec--runtime--memory--virtual_heap) — Byte-addressed contiguous VM memory partitioned into immutable static globals and lazily g
- [8-Byte `BlockHeader` & Object Memory Layout](spec--runtime--memory--object_layout) — Every heap allocation is 8-byte aligned (`ALIGNMENT = 8`) with an 8-byte `BlockHeader` (`H
- [Deterministic Automatic Reference Counting (ARC)](spec--runtime--memory--arc) — Retains (`inc_ref`) and releases (`dec_ref`) heap references deterministically on assignme
- [Segregated Free-List Deallocator & Leak Audit](spec--runtime--memory--deallocator) — Reclaims freed blocks immediately into size-segregated free lists with three-way neighbor 
- [Synchronous Bacon-Rajan Cycle Collector](spec--runtime--memory--cycle_collector) — Detects and collects unreachable reference cycles deterministically using purple-root tria
- [Table-Driven Zero-Cost Exception Unwinding](spec--runtime--memory--unwinding) — Searches `ExceptionHandlerEntry` PC intervals along active call frames on `throw`, matches

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime tree.
- [Runtime VM Architecture](architecture--runtime) — Parent architecture.
- [Memory & ARC Guide](guide--07_memory_and_arc) — Tutorial showcase.
- [Error Handling Guide](guide--08_error_handling) — Exception unwinding tutorial.
