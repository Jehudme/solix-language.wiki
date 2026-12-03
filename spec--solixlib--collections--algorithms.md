> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/collections/algorithms.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.collections` — Algorithms

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/Algorithms.slx`](../../../../../libraries/solixlib/src/collections/Algorithms.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Sorting, binary search & sequence algorithms.

> [!NOTE]
> **Package:** `package solix.collections;` | **Declarations:** class `Algorithms`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `static void sort_int32(List<int32> list)`
- `static void sort_int64(List<int64> list)`
- `static void sort_float64(List<float64> list)`
- `static int32 binary_search_int32(List<int32> list, int32 target_value)`
- `static int32 binary_search_int64(List<int64> list, int64 target_value)`

---

## References

### Uses / Redirects To
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
