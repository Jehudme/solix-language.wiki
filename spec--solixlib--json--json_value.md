> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/json/json_value.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.json` — Json Value

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/json/JsonValue.slx`](../../../../../libraries/solixlib/src/json/JsonValue.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
`JsonValue`, `JsonObject`, `JsonArray`, & `JsonException` (`E0332`).

> [!NOTE]
> **Package:** `package solix.json;` | **Declarations:** class `JsonException`, class `JsonValue`, class `JsonObject`, class `JsonArray`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static JsonValue parse(string json_text)`
- `static JsonValue parse(String json_text)`
- `String stringify()`
- `String stringify(bool pretty)`
- `JsonValue query(string pointer_path)`
- `JsonValue query(String pointer_path)`
- `JsonValue get(string key)`
- `JsonValue get(String key)`
- `JsonValue get(int32 index)`
- `bool has(string key)`
- `bool has(String key)`
- `bool is_null()`
- `bool is_bool()`
- `bool is_boolean()`
- `bool is_number()`
- `bool is_string()`
- `bool is_array()`
- `bool is_object()`
- `int32 size()`
- `String[] keys()`
- `String as_string()`
- `int64 as_int64()`
- `float64 as_float64()`
- `bool as_bool()`
- `bool as_boolean()`
- `String get_string_or(string key, string fallback)`
- `String get_string_or(String key, String fallback)`
- `int64 get_int64_or(string key, int64 fallback)`

---

## References

### Uses / Redirects To
- [Json Index](spec--solixlib--json--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.
- [Stdlib Errors](spec--solixlib--errors--stdlib_errors) — `E0330`–`E0334` structured error codes.

### Used By / Referenced From
- [Json Index](spec--solixlib--json--README) — Parent module category.
