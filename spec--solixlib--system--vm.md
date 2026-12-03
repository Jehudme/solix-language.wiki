> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/system/vm.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.system` — Vm

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/system/Vm.slx`](../../../../../libraries/solixlib/src/system/Vm.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
`Vm::collect_cycles()`, cycle threshold tuning & VM controls.

> [!NOTE]
> **Package:** `package solix.system;` | **Declarations:** class `Vm`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static int64 get_metric(int32 metric_id)`
- `static VmMetrics metrics()`
- `static bool is_container_slxpac()`
- `static bool is_container_slxarc()`
- `static bool is_container_slxb()`
- `static int64 collect_cycles()`
- `static void set_cycle_threshold(int32 threshold)`

---

## References

### Uses / Redirects To
- [System Index](spec--solixlib--system--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.
- [Cycle Collector](spec--runtime--memory--cycle_collector) — Synchronous cycle collection.

### Used By / Referenced From
- [System Index](spec--solixlib--system--README) — Parent module category.
