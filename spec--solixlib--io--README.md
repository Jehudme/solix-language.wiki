> **Documentation Snapshot:** Published for **Solix v3.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/spec/solixlib/io/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# I/O, Filesystem & Streams Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/`](https://github.com/Jehudme/solix-language/blob/v3.7.0/libraries/solixlib/src/io) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix.io` package provides the standard library's terminal I/O, host filesystem access, virtual archive resource resolution, path manipulation, and byte/text streaming abstractions. Rather than exposing raw operating system file descriptors or platform-specific terminal APIs directly to application code, `solix.io` wraps host operations behind ARC-managed Solix classes and interfaces while delegating actual OS interactions through `private static native` bindings into the `__native_solixlib` companion library (`solixlib_native`).

Operations within `solix.io` divide cleanly into three functional tiers. Terminal interaction is handled by [`Console`](spec--solixlib--io--console), which pairs ANSI-styled output and line/character input with [`ConsoleColor`](spec--solixlib--io--enums). Path and filesystem utilities are provided by [`Path`](spec--solixlib--io--path), [`Directory`](spec--solixlib--io--directory), [`File`](spec--solixlib--io--file), and [`Resource`](spec--solixlib--io--resource), which normalize separators to forward slashes and enforce read-only sandboxing (`E0330`) for `mount://` paths inside `.slxpac` archive containers. Finally, sequential and random-access I/O builds on the [`IStream`](spec--solixlib--io--stream_interface) contract, implemented by [`FileStream`](spec--solixlib--io--file_stream) and [`MemoryStream`](spec--solixlib--io--memory_stream) and wrapped by [`StreamReader`](spec--solixlib--io--stream_reader), [`StreamWriter`](spec--solixlib--io--stream_writer), and [`BufferedReader`](spec--solixlib--io--buffered_reader).

> [!NOTE]
> Pure Solix declarations in `solix.io`—specifically [`Enums`](spec--solixlib--io--enums) and [`IStream`](spec--solixlib--io--stream_interface)—compile directly to Solix bytecode with no FFI overhead. All host-backed classes delegate through [`Native Companion`](spec--solixlib--packaging--native_companion), where `solixlib_native` registers multiple symbol name variants via `register_symbol_variants` for VM resolution.

## Module Types

| Spec | Description |
| :--- | :--- |
| [`console`](spec--solixlib--io--console) | Colored stdout/stderr output, variadic `printf`, stdin parsing, and ANSI terminal control (`Console`). |
| [`file`](spec--solixlib--io--file) | Static file read, write, copy, move, delete, and metadata helpers with `mount://` sandboxing (`E0330`). |
| [`directory`](spec--solixlib--io--directory) | Directory existence checks, recursive creation/removal, entry listing, and working directory management. |
| [`path`](spec--solixlib--io--path) | Cross-platform path construction, `/` operator joining, normalization, stem/extension extraction, and `res://` helpers. |
| [`resource`](spec--solixlib--io--resource) | Packaged `res://` asset loader with local filesystem fallback (`Resource`). |
| [`enums`](spec--solixlib--io--enums) | Pure Solix `FileMode`, `SeekOrigin`, and `ConsoleColor` enumerations. |
| [`stream_interface`](spec--solixlib--io--stream_interface) | Base `IStream` read/write/seek/flush/close interface contract. |
| [`file_stream`](spec--solixlib--io--file_stream) | OS-backed buffered/unbuffered `FileStream` implementing `IStream`. |
| [`memory_stream`](spec--solixlib--io--memory_stream) | In-memory expandable byte buffer `MemoryStream` implementing `IStream`. |
| [`buffered_reader`](spec--solixlib--io--buffered_reader) | Line-buffered text reader decorator over `IStream`. |
| [`stream_reader`](spec--solixlib--io--stream_reader) | Text reader over `IStream`. |
| [`stream_writer`](spec--solixlib--io--stream_writer) | Text writer over `IStream`. |

---

## References

### Uses / Redirects To
- [`console`](spec--solixlib--io--console) — Documents `Console` stdout/stderr printing, variadic `printf`, stdin reading, and ANSI terminal control.
- [`file`](spec--solixlib--io--file) — Documents `File` static read/write/metadata operations and `mount://` read-only enforcement (`E0330`).
- [`directory`](spec--solixlib--io--directory) — Documents `Directory` creation, recursive deletion, entry listing, and working directory helpers.
- [`path`](spec--solixlib--io--path) — Documents `Path` object instances, `/` path joining, normalization, and `res://` URI helpers.
- [`resource`](spec--solixlib--io--resource) — Documents `Resource` packaged `res://` asset resolution and local filesystem fallback.
- [`enums`](spec--solixlib--io--enums) — Documents the `FileMode`, `SeekOrigin`, and `ConsoleColor` enumerations used across `solix.io`.
- [`stream_interface`](spec--solixlib--io--stream_interface) — Documents the `IStream` byte-stream contract shared by stream implementations and decorators.
- [`file_stream`](spec--solixlib--io--file_stream) — Documents `FileStream` OS-backed file streaming over `IStream`.
- [`memory_stream`](spec--solixlib--io--memory_stream) — Documents `MemoryStream` in-memory byte buffer streaming over `IStream`.
- [`buffered_reader`](spec--solixlib--io--buffered_reader) — Documents `BufferedReader` line-buffered text reading over `IStream`.
- [`stream_reader`](spec--solixlib--io--stream_reader) — Documents `StreamReader` text decoding over `IStream`.
- [`stream_writer`](spec--solixlib--io--stream_writer) — Documents `StreamWriter` text encoding over `IStream`.
- [`Packaging Native Companion`](spec--solixlib--packaging--native_companion) — Explains the `__native_solixlib` (`solixlib_native`) FFI bridge backing host I/O calls.

### Used By / Referenced From
- [`Solixlib Index`](spec--solixlib--README) — Lists `solix.io` as the standard library I/O and filesystem subsystem.
- [`Hello World Guide`](guide--03_hello_world) — Demonstrates basic program output using `Console::println`.
- [`Resource Staging Spec`](spec--compilation--bundling--resource_staging) — Specifies how `res://` assets referenced by `Resource` and `File` are staged into packages.
