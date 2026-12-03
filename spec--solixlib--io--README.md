> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/io/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# I/O, Filesystem & Streams Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/`](../../../../../libraries/solixlib/src/io/) |
| **Last Verified** | `2026-12-03` |

## Summary
Console I/O, files, directories, paths, `res://` packaged resources, and buffered/memory/file streams (`solix.io`).

## Module Types

| Spec | Description |
| :--- | :--- |
| [console](spec--solixlib--io--console) | Colored stdout/stderr & stdin line/char I/O (`Console`). |
| [file](spec--solixlib--io--file) | Static file read/write helpers (`E0330` on read-only `mount://`). |
| [directory](spec--solixlib--io--directory) | Directory creation, listing & removal helpers. |
| [path](spec--solixlib--io--path) | Cross-platform path join, normalize, stem & extension utilities. |
| [resource](spec--solixlib--io--resource) | Packaged `res://` asset loader with local filesystem fallback. |
| [enums](spec--solixlib--io--enums) | `FileMode`, `SeekOrigin`, and `ConsoleColor` enums. |
| [stream_interface](spec--solixlib--io--stream_interface) | Base `IStream` read/write/seek interface. |
| [file_stream](spec--solixlib--io--file_stream) | OS-backed buffered/unbuffered `FileStream`. |
| [memory_stream](spec--solixlib--io--memory_stream) | In-memory byte buffer `MemoryStream`. |
| [buffered_reader](spec--solixlib--io--buffered_reader) | Line-buffered text reader decorator. |
| [stream_reader](spec--solixlib--io--stream_reader) | Text reader over `IStream`. |
| [stream_writer](spec--solixlib--io--stream_writer) | Text writer over `IStream`. |

---

## References

### Uses / Redirects To
- [console](spec--solixlib--io--console) — Colored stdout/stderr & stdin line/char I/O (`Console`).
- [file](spec--solixlib--io--file) — Static file read/write helpers (`E0330` on read-only `mount://`).
- [directory](spec--solixlib--io--directory) — Directory creation, listing & removal helpers.
- [path](spec--solixlib--io--path) — Cross-platform path join, normalize, stem & extension utilities.
- [resource](spec--solixlib--io--resource) — Packaged `res://` asset loader with local filesystem fallback.
- [enums](spec--solixlib--io--enums) — `FileMode`, `SeekOrigin`, and `ConsoleColor` enums.
- [stream_interface](spec--solixlib--io--stream_interface) — Base `IStream` read/write/seek interface.
- [file_stream](spec--solixlib--io--file_stream) — OS-backed buffered/unbuffered `FileStream`.
- [memory_stream](spec--solixlib--io--memory_stream) — In-memory byte buffer `MemoryStream`.
- [buffered_reader](spec--solixlib--io--buffered_reader) — Line-buffered text reader decorator.
- [stream_reader](spec--solixlib--io--stream_reader) — Text reader over `IStream`.
- [stream_writer](spec--solixlib--io--stream_writer) — Text writer over `IStream`.
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Native `__native_solixlib` backing boundary.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent stdlib tree.
- [Hello World Guide](guide--03_hello_world) — Uses `Console::println`.
- [Resource Staging Spec](spec--compilation--bundling--resource_staging) — Stages `res://` files referenced by `Resource`.
