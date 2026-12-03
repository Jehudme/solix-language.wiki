> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/memory/cycle_collector.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Synchronous Bacon-Rajan Cycle Collector

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/memory/cycle_collector.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Detects and collects unreachable reference cycles deterministically using purple-root trial deletion (`GcColor::Black`, `Gray`, `White`, `Purple`) triggered on buffered thresholds (`cycle_threshold`), explicit `Vm::collect_cycles()`, or budget bounds (`--cycle-budget-us`).

## Memory Contract
* Detects and collects unreachable reference cycles deterministically using purple-root trial deletion (`GcColor::Black`, `Gray`, `White`, `Purple`) triggered on buffered thresholds (`cycle_threshold`), explicit `Vm::collect_cycles()`, or budget bounds (`--cycle-budget-us`).

---

## References

### Uses / Redirects To
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Memory & unwinding traps.
- [Solixlib Vm](spec--solixlib--system--vm) — Explicit cycle collection controls.
- [Cycle Config Error](spec--runtime--errors--cycle_config) — `E0341` cycle configuration error.

### Used By / Referenced From
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
