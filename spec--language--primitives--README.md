> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/primitives/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitives Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/types.rs`](../../../../../crates/solix-common/src/types.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Index of all 16 built-in primitive value and reference types in the Solix language.

> [!NOTE]
> Numeric, `bool`, and `char` types store immediate unboxed values in 64-bit VM registers, whereas `string`, `tuple`, and `array` (`Type[]`) are ARC-managed heap objects.

## Built-In Primitive Types

| Primitive | Description | Width | Range / Form |
| :--- | :--- | :--- | :--- |
| [int8](spec--language--primitives--int8) | Signed 8-bit integer | 1 byte | `-128 ..= 127` |
| [int16](spec--language--primitives--int16) | Signed 16-bit integer | 2 bytes | `-32768 ..= 32767` |
| [int32](spec--language--primitives--int32) | Signed 32-bit integer | 4 bytes | `-2_147_483_648 ..= 2_147_483_647` |
| [int64](spec--language--primitives--int64) | Signed 64-bit integer | 8 bytes | `-2^63 ..= 2^63 - 1` |
| [uint8](spec--language--primitives--uint8) | Unsigned 8-bit byte integer | 1 byte | `0 ..= 255` |
| [uint16](spec--language--primitives--uint16) | Unsigned 16-bit integer | 2 bytes | `0 ..= 65_535` |
| [uint32](spec--language--primitives--uint32) | Unsigned 32-bit integer | 4 bytes | `0 ..= 4_294_967_295` |
| [uint64](spec--language--primitives--uint64) | Unsigned 64-bit integer | 8 bytes | `0 ..= 2^64 - 1` |
| [float32](spec--language--primitives--float32) | Single-precision IEEE 754 float | 4 bytes | `±3.4028235e38` |
| [float64](spec--language--primitives--float64) | Double-precision IEEE 754 float | 8 bytes | `±1.7976931348623157e308` |
| [bool](spec--language--primitives--bool) | Boolean truth value | 1 byte | `true` or `false` |
| [char](spec--language--primitives--char) | 8-bit / Unicode character code unit | 1 byte (char scalar) | Single-quoted literal `'A'` |
| [string](spec--language--primitives--string) | Immutable UTF-8 ARC heap string | Heap reference (ARC) | Quoted literal `"..."` |
| [tuple](spec--language--primitives--tuple) | First-class heterogeneous tuple | 8-byte ARC handle | `(a, b)` or `tuple(a, b)` |
| [void](spec--language--primitives--void) | Unit / empty return type | 0 bytes | N/A (not instantiable) |
| [array](spec--language--primitives--array) | Homogeneous heap-allocated array (`Type[]`) | ARC reference | `[e1, e2]` or `new Type[len]` |

---

## References

### Uses / Redirects To
- [Primitive `int8`](spec--language--primitives--int8) — Signed 8-bit integer
- [Primitive `int16`](spec--language--primitives--int16) — Signed 16-bit integer
- [Primitive `int32`](spec--language--primitives--int32) — Signed 32-bit integer
- [Primitive `int64`](spec--language--primitives--int64) — Signed 64-bit integer
- [Primitive `uint8`](spec--language--primitives--uint8) — Unsigned 8-bit byte integer
- [Primitive `uint16`](spec--language--primitives--uint16) — Unsigned 16-bit integer
- [Primitive `uint32`](spec--language--primitives--uint32) — Unsigned 32-bit integer
- [Primitive `uint64`](spec--language--primitives--uint64) — Unsigned 64-bit integer
- [Primitive `float32`](spec--language--primitives--float32) — Single-precision IEEE 754 float
- [Primitive `float64`](spec--language--primitives--float64) — Double-precision IEEE 754 float
- [Primitive `bool`](spec--language--primitives--bool) — Boolean truth value
- [Primitive `char`](spec--language--primitives--char) — 8-bit / Unicode character code unit
- [Primitive `string`](spec--language--primitives--string) — Immutable UTF-8 ARC heap string
- [Primitive `tuple`](spec--language--primitives--tuple) — First-class heterogeneous tuple
- [Primitive `void`](spec--language--primitives--void) — Unit / empty return type
- [Primitive `array`](spec--language--primitives--array) — Homogeneous heap-allocated array (`Type[]`)
- [Static Type System](spec--language--types) — Composite & nominal type rules.

### Used By / Referenced From
- [Language Specs Index](spec--language--README) — Parent index.
- [Static Type System](spec--language--types) — Type hierarchy root.
- [Lexical Grammar](spec--language--lexical) — Keyword tokens for primitives.
- [Variables & Types Guide](guide--04_variables_and_types) — Beginner tutorial.
