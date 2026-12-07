> **Documentation Snapshot:** Published for **Solix v3.5.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.5.0/docs/spec/solixlib/io/stream_reader.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.io` — Stream Reader

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/StreamReader.slx`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/src/io/StreamReader.slx) |
| **Last Verified** | `2026-12-03` |

## Summary

`StreamReader` in `package solix.io;` provides a high-level text-reading adapter over any [`IStream`](spec--solixlib--io--stream_interface) implementation, such as [`FileStream`](spec--solixlib--io--file_stream) or [`MemoryStream`](spec--solixlib--io--memory_stream). Rather than forcing callers to decode raw `int8[]` chunks or manage line-delimiter boundaries manually, `StreamReader` exposes character-by-character reading, line-by-line iteration, and full-stream consumption into [`String`](spec--solixlib--core--string).

Under the hood, `StreamReader` is a pure-Solix wrapper that composes a [`BufferedReader`](spec--solixlib--io--buffered_reader) instance with its default 4096-byte internal buffer. Every read operation delegates through that `BufferedReader`, ensuring that reading from an unbuffered `FileStream` batches native OS reads into 4096-byte chunks rather than issuing one FFI call per character. Under Solix's Automatic Reference Counting ([ARC](spec--runtime--memory--arc)), `StreamReader` owns a strong reference to its `BufferedReader` and defines a deterministic destructor `~StreamReader()` that closes the reader and its underlying `IStream` when the last reference is released.

> [!NOTE]
> **Pure Solix Composition:** `StreamReader` contains no `private static native` declarations. All buffering and line-parsing logic lives in [`BufferedReader`](spec--solixlib--io--buffered_reader), while `StreamReader` adds `read_to_end()` and independent `closed_flag` state tracking.

## Constructor & RAII Lifecycle

`StreamReader` defines a single public constructor and a deterministic destructor:

```solix
public StreamReader(IStream stream)
```

Constructing a `StreamReader` allocates a `new BufferedReader(stream)` with the default `4096`-byte buffer size and initializes `closed_flag` to `false`. Ownership of `stream` is retained through the nested `BufferedReader` for the lifetime of the `StreamReader`.

```solix
~StreamReader() {
    this.close();
}
```

When ARC collects the `StreamReader`, `~StreamReader()` calls `this.close()`. Inside `close()`, if `closed_flag` is `false`, `StreamReader` calls `this.buffered_reader.close()`—which in turn calls `underlying_stream.close()`—and sets `this.closed_flag = true`. Calling `close()` explicitly is idempotent and prevents any redundant close work during destruction.

> [!IMPORTANT]
> Closing a `StreamReader` also closes the underlying `IStream`. If you need to keep a [`MemoryStream`](spec--solixlib--io--memory_stream) open for further seeking or writing after reading, do not close the `StreamReader` until you are finished with the stream (or call `MemoryStream::to_array()`, which remains valid after `close()`).

## Instance Methods

### `read`

```solix
public int32 read()
```

Checks `this.closed_flag` and throws `IOException("Reader is closed")` if the reader has been closed. Otherwise it delegates to `this.buffered_reader.read()`, returning the next byte/character zero-extended to `0..255` as an `int32`, or `-1` when end-of-stream is reached.

### `read_line`

```solix
public String read_line()
```

Throws `IOException("Reader is closed")` if `closed_flag` is `true`. Otherwise it delegates to `this.buffered_reader.read_line()`, returning the next line without its trailing `\n` or `\r\n` terminator, or `null` when the stream is already at EOF before any characters are read.

### `read_to_end`

```solix
public String read_to_end()
```

Throws `IOException("Reader is closed")` if `closed_flag` is `true`. Otherwise it allocates a [`StringBuilder`](spec--solixlib--core--string_builder) and loops calling `this.buffered_reader.read()` until `-1` is returned, appending each `(char)current_char` and returning `content_builder.to_string()`. If the stream is already at EOF, `read_to_end()` returns an empty `String` (`""`) rather than `null`.

### `close`

```solix
public void close()
```

Idempotently closes the nested `BufferedReader` (and therefore the underlying `IStream`) and sets `this.closed_flag = true`. Repeated calls to `close()` are safe no-ops.

## Example

```solix
package app.text;

import solix.core.String;
import solix.io.Console;
import solix.io.FileMode;
import solix.io.FileStream;
import solix.io.StreamReader;

public class Main {
    public static int32 main() {
        FileStream input_stream = new FileStream("notes.txt", FileMode::READ);
        StreamReader text_reader = new StreamReader(input_stream);

        String current_line = text_reader.read_line();
        while (current_line != null) {
            Console::println(current_line.to_string());
            current_line = text_reader.read_line();
        }

        text_reader.close();
        return 0;
    }
}
```

## References

### Uses / Redirects To
- [I/O Index](spec--solixlib--io--README) — Parent `solix.io` category overview.
- [Stream Interface](spec--solixlib--io--stream_interface) — Base `IStream` abstraction accepted by `StreamReader`.
- [Buffered Reader](spec--solixlib--io--buffered_reader) — Underlying 4096-byte buffered decorator used by `StreamReader`.
- [String Builder](spec--solixlib--core--string_builder) — Mutable character buffer used by `read_to_end()`.
- [ARC Memory Model](spec--runtime--memory--arc) — Deterministic reference counting governing `~StreamReader()`.

### Used By / Referenced From
- [I/O Index](spec--solixlib--io--README) — Indexes `StreamReader` as the text-reading decorator over `IStream`.
- [File Stream](spec--solixlib--io--file_stream) — Pairs with `StreamReader` for buffered text reads over OS files.
- [Memory Stream](spec--solixlib--io--memory_stream) — Pairs with `StreamReader` for reading text from in-memory byte buffers.
