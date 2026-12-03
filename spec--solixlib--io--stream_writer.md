> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/io/stream_writer.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.io` — Stream Writer

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/StreamWriter.slx`](../../../../../libraries/solixlib/src/io/StreamWriter.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Text writer over `IStream`.

> [!NOTE]
> **Package:** `package solix.io;` | **Declarations:** class `StreamWriter`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `void write(string text)`
- `void write(String text)`
- `void write_line(string text)`
- `void write_line(String text)`
- `void write_line()`
- `void flush()`
- `void close()`

---

## References

### Uses / Redirects To
- [Io Index](spec--solixlib--io--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Io Index](spec--solixlib--io--README) — Parent module category.
