> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/io/file_stream.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.io` — File Stream

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/FileStream.slx`](../../../../../libraries/solixlib/src/io/FileStream.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
OS-backed buffered/unbuffered `FileStream`.

> [!NOTE]
> **Package:** `package solix.io;` | **Declarations:** class `FileStream`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `int32 read(int8[] buffer, int32 offset, int32 count)`
- `void write(int8[] buffer, int32 offset, int32 count)`
- `int32 read_byte()`
- `void write_byte(int32 value)`
- `int64 seek(int64 offset, SeekOrigin origin)`
- `void flush()`
- `void close()`
- `int64 length()`
- `int64 position()`
- `bool can_read()`
- `bool can_write()`
- `bool can_seek()`
- `bool is_closed()`

---

## References

### Uses / Redirects To
- [Io Index](spec--solixlib--io--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Io Index](spec--solixlib--io--README) — Parent module category.
