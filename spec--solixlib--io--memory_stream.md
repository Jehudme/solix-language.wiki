> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/io/memory_stream.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.io` — Memory Stream

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/MemoryStream.slx`](../../../../../libraries/solixlib/src/io/MemoryStream.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
In-memory byte buffer `MemoryStream`.

> [!NOTE]
> **Package:** `package solix.io;` | **Declarations:** class `MemoryStream`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `int32 read(int8[] destination_buffer, int32 target_offset, int32 bytes_to_read)`
- `void write(int8[] source_buffer, int32 source_offset, int32 bytes_to_write)`
- `int32 read_byte()`
- `void write_byte(int32 byte_value)`
- `int64 seek(int64 byte_offset, SeekOrigin seek_origin)`
- `void flush()`
- `void close()`
- `int64 length()`
- `int64 position()`
- `int8[] to_array()`
- `bool can_read()`
- `bool can_write()`
- `bool can_seek()`

---

## References

### Uses / Redirects To
- [Io Index](spec--solixlib--io--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Io Index](spec--solixlib--io--README) — Parent module category.
