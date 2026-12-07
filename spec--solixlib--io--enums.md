> **Documentation Snapshot:** Published for **Solix v3.5.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.5.0/docs/spec/solixlib/io/enums.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.io` — Enums

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/io/Enums.slx`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/src/io/Enums.slx) |
| **Last Verified** | `2026-12-03` |

## Summary

The `Enums` module under `package solix.io;` defines three core enumerations shared across terminal output and stream-based file operations: `FileMode`, `SeekOrigin`, and `ConsoleColor`. By encoding file access modes, stream cursor anchors, and terminal palette choices as strongly typed enum values rather than raw integer literals, the standard library prevents invalid mode flags at compile time and provides self-documenting call sites across [`Console`](spec--solixlib--io--console), [`IStream`](spec--solixlib--io--stream_interface), and [`FileStream`](spec--solixlib--io--file_stream).

All three enumerations are pure Solix declarations compiled directly into bytecode without any `__native_solixlib` FFI bindings. At runtime, enum values behave as unboxed 32-bit integer discriminants with zero ARC heap allocation or destructor overhead. When passed to native-backed APIs such as `Console::set_color` or `FileStream` constructors, the Solix wrapper casts the enum value to `int32` before crossing the native boundary into `solixlib_native`.

> [!NOTE]
> Although `Enums.slx` contains zero native calls, the integer values of `FileMode`, `SeekOrigin`, and `ConsoleColor` form an implicit ABI contract with [`console_io.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/natives/solixlib_native/src/console_io.rs). Changing any discriminant in `Enums.slx` requires updating the corresponding `match` arms in `solixlib_native`.

## `FileMode`

`FileMode` specifies how [`FileStream`](spec--solixlib--io--file_stream) opens or creates an underlying OS file handle when calling `filestream_native_open` in `solixlib_native`. `FileMode::READ` (`0`) opens an existing file for read-only access without creating it if missing. `FileMode::WRITE` (`1`) opens a file for writing, creating it if absent and truncating any existing contents to zero bytes. `FileMode::APPEND` (`2`) opens or creates a file with all writes positioned at the end of the file. `FileMode::READ_WRITE` (`3`) opens or creates a file with both read and write permissions enabled without truncating existing data.

```solix
public enum FileMode {
    READ = 0,
    WRITE = 1,
    APPEND = 2,
    READ_WRITE = 3,
}
```

## `SeekOrigin`

`SeekOrigin` defines the reference anchor used by [`IStream::seek`](spec--solixlib--io--stream_interface) and [`FileStream::seek`](spec--solixlib--io--file_stream) to compute a new byte offset within a stream. `SeekOrigin::BEGIN` (`0`) interprets the offset relative to byte `0` at the start of the stream (`SeekFrom::Start` in Rust). `SeekOrigin::CURRENT` (`1`) adds the signed offset to the stream's current cursor position (`SeekFrom::Current`). `SeekOrigin::END` (`2`) applies the signed offset relative to the end of the stream (`SeekFrom::End`).

```solix
public enum SeekOrigin {
    BEGIN = 0,
    CURRENT = 1,
    END = 2,
}
```

## `ConsoleColor`

`ConsoleColor` represents the foreground color options accepted by [`Console::set_color`](spec--solixlib--io--console). The enum assigns sequential integer values from `0` through `8` for `BLACK`, `RED`, `GREEN`, `YELLOW`, `BLUE`, `MAGENTA`, `CYAN`, `WHITE`, and `RESET`. Calling `Console::set_color(ConsoleColor::RESET)` or `Console::reset_color()` restores the terminal's default attributes via `\x1b[0m`.

```solix
public enum ConsoleColor {
    BLACK = 0,
    RED = 1,
    GREEN = 2,
    YELLOW = 3,
    BLUE = 4,
    MAGENTA = 5,
    CYAN = 6,
    WHITE = 7,
    RESET = 8,
}
```

> [!WARNING]
> In [`console_io.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/natives/solixlib_native/src/console_io.rs), `console_native_set_color` maps integer codes using a Windows-console-ordered table (`0` = Black, `1` = Blue, `2` = Green, `3` = Cyan, `4` = Red, `5` = Magenta, `6` = Yellow, `7` = White, `8` = Gray, `_` = `\x1b[0m`), which differs from the `ConsoleColor` enum discriminants for `RED`/`BLUE` and `YELLOW`/`CYAN` as well as `RESET` (`8`). Use `Console::reset_color()` to reliably emit `\x1b[0m`, and prefer `Console::error`, `Console::warning`, `Console::info`, or `Console::success` for semantic diagnostic coloring.

## Usage Example

The following `GL-0011`-compliant example demonstrates resolving `FileMode`, `SeekOrigin`, and `ConsoleColor` variants using `::` scope resolution alongside [`Console`](spec--solixlib--io--console) output.

```solix
package app.demo;

import solix.io.Console;
import solix.io.ConsoleColor;
import solix.io.FileMode;
import solix.io.SeekOrigin;

public class Main {
    public static int32 main() {
        FileMode open_mode = FileMode::READ_WRITE;
        SeekOrigin seek_anchor = SeekOrigin::BEGIN;
        ConsoleColor status_color = ConsoleColor::GREEN;

        Console::set_color(status_color);
        Console::println("Configured stream mode and seek origin.");
        Console::reset_color();

        if (open_mode == FileMode::READ_WRITE && seek_anchor == SeekOrigin::BEGIN) {
            Console::info("Ready for random-access stream operations.");
        }
        return 0;
    }
}
```

---

## References

### Uses / Redirects To
- [`Io Index`](spec--solixlib--io--README) — Parent `solix.io` category overview and module directory.
- [`Console`](spec--solixlib--io--console) — Consumes `ConsoleColor` in `Console::set_color`.
- [`Stream Interface`](spec--solixlib--io--stream_interface) — Consumes `SeekOrigin` in `IStream::seek`.
- [`FileStream`](spec--solixlib--io--file_stream) — Consumes `FileMode` when opening OS file handles and `SeekOrigin` when seeking.

### Used By / Referenced From
- [`Io Index`](spec--solixlib--io--README) — Indexes `enums.md` as the pure Solix enumeration specification for `solix.io`.
- [`Console`](spec--solixlib--io--console) — Documents `Console::set_color(ConsoleColor color)`.
- [`Stream Interface`](spec--solixlib--io--stream_interface) — Documents `IStream::seek(int64 offset, SeekOrigin origin)`.
