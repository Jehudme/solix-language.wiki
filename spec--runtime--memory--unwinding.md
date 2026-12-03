> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/memory/unwinding.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Table-Driven Zero-Cost Exception Unwinding

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/exceptions/unwinder.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Searches `ExceptionHandlerEntry` PC intervals along active call frames on `throw`, matches typed `catch` vtables, executes every `finally` block in order, drops intermediate frame ARC locals & destructors, and surfaces uncaught exceptions (`R0014`).

## Memory Contract
* Searches `ExceptionHandlerEntry` PC intervals along active call frames on `throw`, matches typed `catch` vtables, executes every `finally` block in order, drops intermediate frame ARC locals & destructors, and surfaces uncaught exceptions (`R0014`).

---

## References

### Uses / Redirects To
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Memory & unwinding traps.
- [Throw Statement](spec--language--statements--control_flow--throw) — Initiates stack unwinding.

### Used By / Referenced From
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
