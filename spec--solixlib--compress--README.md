> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/compress/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compression Codecs Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/compress/`](../../../../../libraries/solixlib/src/compress/) |
| **Last Verified** | `2026-12-03` |

## Summary
Gzip, Zlib, and raw Deflate compression/decompression APIs (`E0334`) (`solix.compress`).

## Module Types

| Spec | Description |
| :--- | :--- |
| [gzip](spec--solixlib--compress--gzip) | `Gzip` compressor/decompressor & `CompressionException` (`E0334`). |
| [zlib](spec--solixlib--compress--zlib) | `Zlib` compressor/decompressor (`E0334`). |
| [deflate](spec--solixlib--compress--deflate) | Raw `Deflate` stream compressor/decompressor (`E0334`). |

---

## References

### Uses / Redirects To
- [gzip](spec--solixlib--compress--gzip) — `Gzip` compressor/decompressor & `CompressionException` (`E0334`).
- [zlib](spec--solixlib--compress--zlib) — `Zlib` compressor/decompressor (`E0334`).
- [deflate](spec--solixlib--compress--deflate) — Raw `Deflate` stream compressor/decompressor (`E0334`).
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Native `__native_solixlib` backing boundary.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent stdlib tree.
