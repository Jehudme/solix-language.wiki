> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/time/stopwatch.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.time` — Stopwatch

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/time/Stopwatch.slx`](../../../../../libraries/solixlib/src/time/Stopwatch.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Start/stop/reset elapsed timer helper.

> [!NOTE]
> **Package:** `package solix.time;` | **Declarations:** class `Stopwatch`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static Stopwatch start_new()`
- `void start()`
- `void stop()`
- `void reset()`
- `void restart()`
- `bool is_running()`
- `Duration elapsed()`
- `int64 elapsed_nanos()`
- `int64 elapsed_millis()`
- `static void sleep(int64 milliseconds)`

---

## References

### Uses / Redirects To
- [Time Index](spec--solixlib--time--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Time Index](spec--solixlib--time--README) — Parent module category.
