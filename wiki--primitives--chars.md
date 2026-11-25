> **Documentation Snapshot:** Published for **Solix v2.0.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v2.0.1/docs/wiki/primitives/chars.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Characters Reference

The `char` type represents a single 8-bit ASCII character value (`0x00` to `0x7F`, 0–127):
* **Storage Width:** 8 bits (1 byte, 1-byte alignment).
* **Enclosure:** Single quotes `'...'`.
* **Default Value:** `'\0'` (Null character).

```solix
char latin_letter = 'A';
char digit_symbol = '9';
char hash_mark    = '#';
char newline_char = '\n';
```

## Escape Sequences

* `\n`: Line feed (U+000A)
* `\r`: Carriage return (U+000D)
* `\t`: Horizontal tab (U+0009)
* `\\`: Backslash (U+005C)
* `\'`: Single quotation mark (U+0027)
* `\"`: Double quotation mark (U+0022)
* `\0`: Null character (U+0000)

## Further Reading

* [Built-in Primitives Index](wiki--primitives--README): Overview of all primitive types.
* [Booleans Reference](wiki--primitives--booleans): Truth values in Solix.
* [Variables & Types Guide](guide--02_variables_and_types): Working with types and Unicode strings.
