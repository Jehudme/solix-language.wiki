> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/math/random.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.math` — Random

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/math/Random.slx`](../../../../../libraries/solixlib/src/math/Random.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Seeded deterministic `Random` number generator.

> [!NOTE]
> **Package:** `package solix.math;` | **Declarations:** class `Random`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `int64 next_int64()`
- `int32 next_int32()`
- `int32 next_int32(int32 upper_bound)`
- `int32 next_int32(int32 lower_bound, int32 upper_bound)`
- `int32 next_int()`
- `int32 next_int(int32 upper_bound)`
- `int32 next_int(int32 lower_bound, int32 upper_bound)`
- `float64 next_float64()`
- `float64 next_double()`
- `bool next_bool()`
- `void next_bytes(int8[] target_buffer)`

---

## References

### Uses / Redirects To
- [Math Index](spec--solixlib--math--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Math Index](spec--solixlib--math--README) — Parent module category.
