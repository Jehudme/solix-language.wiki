> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/compress/gzip.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.compress` — Gzip

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/compress/Gzip.slx`](../../../../../libraries/solixlib/src/compress/Gzip.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
`Gzip` compressor/decompressor & `CompressionException` (`E0334`).

> [!NOTE]
> **Package:** `package solix.compress;` | **Declarations:** class `CompressionException`, class `Gzip`
> **Implementation Boundary:** Native-backed via `private static native` -> `__native_solixlib` (`solixlib_native`).

## Exported Public Signatures (Excerpt)
- `static int8[] compress(int8[] uncompressed_data)`
- `static int8[] decompress(int8[] compressed_data)`
- `static int8[] compress_string(string text)`
- `static int8[] compress_string(String text)`
- `static String decompress_to_string(int8[] compressed_data)`

---

## References

### Uses / Redirects To
- [Compress Index](spec--solixlib--compress--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.
- [Stdlib Errors](spec--solixlib--errors--stdlib_errors) — `E0330`–`E0334` structured error codes.

### Used By / Referenced From
- [Compress Index](spec--solixlib--compress--README) — Parent module category.
