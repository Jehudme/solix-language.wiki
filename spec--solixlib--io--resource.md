> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/io/resource.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.io` — Resource

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/Resource.slx`](../../../../../libraries/solixlib/src/io/Resource.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Packaged `res://` asset loader with local filesystem fallback.

> [!NOTE]
> **Package:** `package solix.io;` | **Declarations:** class `Resource`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static String get_resource_directory()`
- `static String get_path(string relative_path)`
- `static String get_path(String relative_path)`
- `static bool exists(string relative_path)`
- `static bool exists(String relative_path)`
- `static String read_all_text(string relative_path)`
- `static String read_all_text(String relative_path)`
- `static List<String> read_all_lines(string relative_path)`
- `static List<String> read_all_lines(String relative_path)`

---

## References

### Uses / Redirects To
- [Io Index](spec--solixlib--io--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.
- [Resource Staging](spec--compilation--bundling--resource_staging) — `res://` container bundling.

### Used By / Referenced From
- [Io Index](spec--solixlib--io--README) — Parent module category.
