> **Documentation Snapshot:** Published for **Solix v3.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/spec/runtime/memory/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Memory & ARC Management Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/memory/`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-runtime/src/memory) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix runtime memory subsystem provides deterministic, pause-free object lifecycle management without a stop-the-world tracing garbage collector. All guest allocations reside inside a byte-addressed [`VirtualHeap`](spec--runtime--memory--virtual_heap) that partitions a contiguous Rust `Vec<u8>` buffer into an immutable static global region at the base and a lazily committed dynamic heap above it, capped by a configurable `dynamic_capacity` (`DEFAULT_HEAP_SIZE = 64 MiB`). Because every memory module in `crates/solix-runtime/src/memory/` and `crates/solix-runtime/src/exceptions/unwinder.rs` compiles under `#![forbid(unsafe_code)]`, all guest pointer arithmetic, header decoding, and slot bounds checks are enforced through safe Rust slice indexing and explicit [`RuntimeError`](spec--runtime--errors--runtime_traps) traps rather than raw host pointers.

Every dynamic allocation is 8-byte aligned and prefixed by an 8-byte [`BlockHeader`](spec--runtime--memory--object_layout) that packs a 32-bit payload size, a 4-bit `BlockTag` classification, a 2-bit `GcColor` marker, and a 26-bit `ref_count` (`MAX_REF_COUNT = 0x03FF_FFFF` as the immortal sentinel). Assignments, argument passing, and scope exits maintain reference counts deterministically via [`arc`](spec--runtime--memory--arc) primitives (`inc_ref` and `dec_ref`), executing `~ClassName()` destructors synchronously on the exact instruction where the strong count reaches zero and draining nested object graphs iteratively through `release_worklist` to prevent host stack overflow. Non-owning `weak` fields are tracked separately by a lazily allocated `WeakTracker` using monotonic 64-bit generation tokens so dangling weak references yield `null` even after address reuse.

When cyclic object graphs prevent strong reference counts from reaching zero naturally, non-zero decrements on reference-bearing blocks buffer purple candidate roots for the synchronous Bacon-Rajan [`CycleCollector`](spec--runtime--memory--cycle_collector), which runs bounded trial deletion under `cycle_budget_us` and safely sequences destructors before physical reclamation. Freed blocks return immediately to O(1) `quick_lists` or the coalescing [`FreeListManager`](spec--runtime--memory--deallocator), while control-flow exits caused by `throw` rely on table-driven [`ExceptionHandlerEntry` unwinding](spec--runtime--memory--unwinding) to run `finally` blocks and release intermediate frame ARC locals deterministically.

> [!NOTE]
> For the end-to-end systems view linking memory management to bytecode dispatch, Cranelift JIT inline bump allocation, and the C-ABI native bridge, consult the [Runtime VM Architecture](architecture--runtime).

## Memory Components

| Component | Purpose | Specification |
| :--- | :--- | :--- |
| **Virtual Heap** | Partitioned static + dynamic heap buffer, quick-lists, bump allocation, and `R0001` capacity enforcement | [Virtual Heap (`VirtualHeap`)](spec--runtime--memory--virtual_heap) |
| **Object Layout** | 8-byte alignment, 64-bit `BlockHeader` bitfield packing, `MAX_REF_COUNT`, `BlockTag`, and `GcColor` | [8-Byte `BlockHeader` & Object Memory Layout](spec--runtime--memory--object_layout) |
| **Deterministic ARC** | Immediate `inc_ref`/`dec_ref`, `~ClassName()` execution, `release_worklist`, and `weak` generation checks | [Deterministic Automatic Reference Counting (ARC)](spec--runtime--memory--arc) |
| **Free-List Deallocator** | 32-bin power-of-two `FreeListManager`, bidirectional coalescing, and shutdown `R0019` leak verification | [Segregated Free-List Deallocator & Leak Audit](spec--runtime--memory--deallocator) |
| **Cycle Collector** | Synchronous Bacon-Rajan purple-root trial deletion, `cycle_budget_us` slicing, and `E0341` config checks | [Synchronous Bacon-Rajan Cycle Collector](spec--runtime--memory--cycle_collector) |
| **Exception Unwinding** | Table-driven `ExceptionHandlerEntry` PC search, typed `catch` vtables, `finally`, and ARC frame drops | [Table-Driven Zero-Cost Exception Unwinding](spec--runtime--memory--unwinding) |

---

## References

### Uses / Redirects To
- [Virtual Heap (`VirtualHeap`)](spec--runtime--memory--virtual_heap) — Specifies the partitioned static and dynamic byte buffer, lazy commit growth, quick-lists, and `OutOfMemory` (`R0001`) enforcement.
- [8-Byte `BlockHeader` & Object Memory Layout](spec--runtime--memory--object_layout) — Specifies the 8-byte aligned payload layout, 64-bit `BlockHeader` bitfields, `BlockTag` variants, `GcColor` states, and `MAX_REF_COUNT` immortal sentinel.
- [Deterministic Automatic Reference Counting (ARC)](spec--runtime--memory--arc) — Specifies `inc_ref`, `dec_ref`, `release_reference` worklist traversal, immediate `~ClassName()` destructor invocation, and `WeakTracker` generation validation.
- [Segregated Free-List Deallocator & Leak Audit](spec--runtime--memory--deallocator) — Specifies `FreeListManager` O(1) bitmask bin lookup, block splitting, bidirectional neighbor coalescing, and `verify_clean_memory` (`R0019`) shutdown checks.
- [Synchronous Bacon-Rajan Cycle Collector](spec--runtime--memory--cycle_collector) — Specifies `MarkGray`, `Scan`, and `CollectWhite` trial deletion, destructor shielding in `collect_cycles`, and `cycle_budget_us` time slicing.
- [Table-Driven Zero-Cost Exception Unwinding](spec--runtime--memory--unwinding) — Specifies `find_matching_handler`, innermost-scope `ExceptionHandlerEntry` resolution, `try_ref_regs` RAII cleanup, and `R0014` uncaught exception traps.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Indexes the memory subsystem alongside loader, execution, FFI, embedding, and error specifications.
- [Runtime VM Architecture](architecture--runtime) — Integrates `VirtualHeap`, ARC, cycle collection, and unwinding into the overall virtual machine execution model.
- [Memory & ARC Guide](guide--07_memory_and_arc) — Introduces user-facing Solix ownership, `weak` fields, and deterministic destructors backed by these runtime contracts.
- [Error Handling Guide](guide--08_error_handling) — Demonstrates `try`, `catch`, and `finally` control flow powered by the table-driven unwinder.
