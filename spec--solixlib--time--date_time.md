> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/time/date_time.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.time` — Date Time

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/time/DateTime.slx`](../../../../../libraries/solixlib/src/time/DateTime.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
UTC/local calendar date-time formatting & arithmetic.

> [!NOTE]
> **Package:** `package solix.time;` | **Declarations:** class `DateTime`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static DateTime now()`
- `static DateTime now_local()`
- `static DateTime now_utc()`
- `static DateTime utc_now()`
- `static DateTime from_epoch_millis(int64 epoch_ms, bool is_utc)`
- `int64 epoch_millis()`
- `bool is_utc()`
- `int32 year()`
- `int32 month()`
- `int32 day()`
- `int32 hour()`
- `int32 minute()`
- `int32 second()`
- `int32 millisecond()`
- `DateTime add(Duration duration)`
- `DateTime subtract(Duration duration)`
- `Duration subtract(DateTime earlier_time)`
- `bool equals(DateTime other_time)`
- `int32 compare_to(DateTime other_time)`
- `DateTime clone()`
- `String to_iso_string()`
- `String to_string()`

---

## References

### Uses / Redirects To
- [Time Index](spec--solixlib--time--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Time Index](spec--solixlib--time--README) — Parent module category.
