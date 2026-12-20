> **Documentation Snapshot:** Published for **Solix v3.10.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.0/docs/spec/language/primitives/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitives Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/types.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-common/src/types.rs), [`crates/solix-common/src/tokens.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-common/src/tokens.rs), [`crates/solix-compilation/src/phases/binder/type_resolver.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-compilation/src/phases/binder/type_resolver.rs), [`crates/solix-runtime/src/value/model.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-runtime/src/value/model.rs) |
| **Last Verified** | `2026-12-04` |

## Summary

The Solix primitives subsystem defines all `16` built-in value, unit, and aggregate types that form the foundation of the [Static Type System](spec--language--types) without requiring user-defined `class`, `interface`, or `enum` declarations. Solix partitions these built-ins along a strict value-versus-reference boundary: twelve machine-width scalar primitives—four signed two's complement integers ([`int8`](spec--language--primitives--int8), [`int16`](spec--language--primitives--int16), [`int32`](spec--language--primitives--int32), [`int64`](spec--language--primitives--int64)), four unsigned integers ([`uint8`](spec--language--primitives--uint8), [`uint16`](spec--language--primitives--uint16), [`uint32`](spec--language--primitives--uint32), [`uint64`](spec--language--primitives--uint64)), two IEEE-754 floating-point types ([`float32`](spec--language--primitives--float32), [`float64`](spec--language--primitives--float64)), [`bool`](spec--language--primitives--bool), and [`char`](spec--language--primitives--char)—are non-nullable value types copied by value with zero heap allocation or ARC overhead. Alongside them stand the zero-byte unit return type [`void`](spec--language--primitives--void) and three built-in heap reference aggregates—[`string`](spec--language--primitives--string), [`tuple`](spec--language--primitives--tuple), and [`array`](spec--language--primitives--array) (`Type[]`).

Fourteen primitive keywords (`void`, `bool`, `char`, `tuple`, `int8`..`int64`, `uint8`..`uint64`, `float32`, `float64`) are reserved globally in the [Lexical Grammar](spec--language--lexical), while `string` and C-family scalar aliases (`byte`, `short`, `int`, `long`, `ubyte`, `ushort`, `uint`, `ulong`, `float`, `double`) resolve contextually in type positions. Untyped numeric literals infer canonical default widths (`int32`, `int64`, `uint32`, `uint64`, `float64`), narrow contextually when constant bounds fit the expected scalar target, widen strictly along lossless paths documented in [Static Type System](spec--language--types), and require explicit [`cast(expr, TargetType)`](spec--language--expressions--cast) whenever precision or range could be lost.

> [!IMPORTANT]
> Scalar primitives are strictly non-nullable: assigning `null` fails with `E0203` (`TypeMismatch`), marking a scalar field `weak` fails with `E0229` (`InvalidWeakModifier`), using a scalar in `instanceof` fails with `E0270` (`InvalidTypeForInstanceOf`), and using `void` outside a callable return type fails with `E0254` (`VoidTypeNotAllowedHere`).

> [!NOTE]
> **Compiler & Runtime Lowering:** Type-annotation resolution, contextual literal narrowing, and widening checks are detailed in [Binder Type Resolver](spec--compilation--pipeline--binder--type_resolver) and [Binder Type Checking](spec--compilation--pipeline--binder--type_checking). Unboxed 64-bit register encoding, packed heap field/array storage, ARC omission for scalars, and runtime traps are specified in the [Runtime Value Model](spec--runtime--execution--value_model), [Object Layout](spec--runtime--memory--object_layout), [ARC Memory Management](spec--runtime--memory--arc), and [Runtime Traps](spec--runtime--errors--runtime_traps).

## Built-In Primitive Types

| Primitive | C-Alias | Kind | Width (`sizeof`) | Range / Form | `default(...)` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [`int8`](spec--language--primitives--int8) | `byte` | Signed scalar | `1` byte | `-128 ..= 127` | `0` |
| [`int16`](spec--language--primitives--int16) | `short` | Signed scalar | `2` bytes | `-32_768 ..= 32_767` | `0` |
| [`int32`](spec--language--primitives--int32) | `int` | Signed scalar | `4` bytes | `-2_147_483_648 ..= 2_147_483_647` | `0` |
| [`int64`](spec--language--primitives--int64) | `long` | Signed scalar | `8` bytes | `-9_223_372_036_854_775_808 ..= 9_223_372_036_854_775_807` | `0` |
| [`uint8`](spec--language--primitives--uint8) | `ubyte` | Unsigned scalar | `1` byte | `0 ..= 255` | `0` |
| [`uint16`](spec--language--primitives--uint16) | `ushort` | Unsigned scalar | `2` bytes | `0 ..= 65_535` | `0` |
| [`uint32`](spec--language--primitives--uint32) | `uint` | Unsigned scalar | `4` bytes | `0 ..= 4_294_967_295` | `0` |
| [`uint64`](spec--language--primitives--uint64) | `ulong` | Unsigned scalar | `8` bytes | `0 ..= 18_446_744_073_709_551_615` | `0` |
| [`float32`](spec--language--primitives--float32) | `float` | IEEE-754 scalar | `4` bytes | Single precision (`±3.4028235e38`, 24-bit significand) | `0.0` |
| [`float64`](spec--language--primitives--float64) | `double` | IEEE-754 scalar | `8` bytes | Double precision (`±1.7976931348623157e308`, 53-bit significand) | `0.0` |
| [`bool`](spec--language--primitives--bool) | — | Boolean scalar | `1` byte | `true` or `false` | `false` |
| [`char`](spec--language--primitives--char) | — | ASCII char scalar | `1` byte | Single-quoted `'A'` (`0x00 ..= 0xFF`) | `'\0'` |
| [`string`](spec--language--primitives--string) | — | Immutable UTF-8 ref | Heap ref | Double-quoted `"..."` (`std.string`) | `null` |
| [`tuple`](spec--language--primitives--tuple) | — | Heterogeneous ref | `8`-byte handle | `(first, second)` or `tuple<...>` | `null` |
| [`array`](spec--language--primitives--array) | — | Homogeneous ref | Heap ref | `Type[]`, `[a, b]`, or `new Type[len]` | `null` |
| [`void`](spec--language--primitives--void) | — | Unit return type | `0` bytes | Return type only (not instantiable) | *(disallowed)* |

## Shared Integer Literal Grammar & Universal Scalar Rules

All eight integer primitives (`int8`..`int64`, `uint8`..`uint64`) share one literal grammar and one set of lexical, modifier, and ARC contracts—avoiding repetition across the individual integer pages:

```ebnf
signed_int_lit   ::= [ "-" ] integer_literal ;
integer_literal  ::= decimal_lit | hex_lit | binary_lit ;
decimal_lit      ::= ( "0" | NON_ZERO_DIGIT { DIGIT | "_" } ) [ "L" | "l" ] ;
hex_lit          ::= "0" ( "x" | "X" ) HEX_DIGIT { HEX_DIGIT | "_" } [ "L" | "l" ] ;
binary_lit       ::= "0" ( "b" | "B" ) ( "0" | "1" ) { "0" | "1" | "_" } [ "L" | "l" ] ;
```

- **Lexical & Parsing Diagnostics:** Missing hex/binary digits emit `E0014`/`E0015`; leading-zero multi-digit decimals (e.g., `07`) emit `E0016`; leading, trailing, or consecutive `_` separators emit `E0017`; values exceeding `2^64 - 1` emit `E0150` (`IntegerLiteralOverflow`). Type-position syntax errors emit `E0105`, `E0110`, `E0157`, or `E0169`.
- **Context & Modifiers:** Integer types are valid in variables, fields, parameters, return types, `alias` targets, generics, arrays, tuples, `switch` cases, array lengths/subscripts, `sizeof`, `default`, and `cast`. Local integer variables permit only `const` (`E0117` rejects other modifiers; `E0287` requires a constant initializer; `E0210` forbids mutation). Class fields accept one visibility modifier (`E0172`/`E0173`), `static`, `const`, and `extern` (`E0154` forbids initializers on `extern`), and reject `weak` (`E0229`). Only `int32` and `void` are valid `main()` return types (`E0243`). Reading an uninitialized local triggers `E0272`. Throwing or catching a primitive fails with `E0316`/`E0315`.
- **Operators, Wrapping & Runtime Traps:** All integer types support `+`, `-`, `*`, `/`, `%`, unary `+`/`-`/`~`/`++`/`--`, bitwise `&`/`|`/`^`/`<<`/`>>` (`E0288` on non-integers; bitwise results preserve the left operand's type), and comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`), while rejecting logical `!` and non-`bool` conditions (`E0203`/`E0249`). `enum` variants assign implicitly to any integer type. Arithmetic wraps in two's complement; integer `/` or `%` by `0` traps with `R0003` (`DivideByZero`); negative shift counts trap with `R0026` (`InvalidOperand`); incompatible runtime casts trap with `R0006` (`InvalidCast`).
- **ARC Guarantee:** All integer scalars copy by value, hold no heap identity, emit zero ARC retain/release barriers, and are never traced by the cycle collector.

---

## References

### Uses / Redirects To
- [Primitive `int8`](spec--language--primitives--int8) — Normative specification for 1-byte signed integers (`-128 ..= 127`).
- [Primitive `int16`](spec--language--primitives--int16) — Normative specification for 2-byte signed integers (`-32_768 ..= 32_767`).
- [Primitive `int32`](spec--language--primitives--int32) — Normative specification for 4-byte signed integers, default integer literals, and `main()` return values.
- [Primitive `int64`](spec--language--primitives--int64) — Normative specification for 8-byte signed integers and 64-bit integer arithmetic.
- [Primitive `uint8`](spec--language--primitives--uint8) — Normative specification for 1-byte unsigned integers (`0 ..= 255`).
- [Primitive `uint16`](spec--language--primitives--uint16) — Normative specification for 2-byte unsigned integers (`0 ..= 65_535`).
- [Primitive `uint32`](spec--language--primitives--uint32) — Normative specification for 4-byte unsigned integers (`0 ..= 4_294_967_295`).
- [Primitive `uint64`](spec--language--primitives--uint64) — Normative specification for 8-byte unsigned integers (`0 ..= 2^64 - 1`).
- [Primitive `float32`](spec--language--primitives--float32) — Normative specification for single-precision IEEE-754 floating-point scalars.
- [Primitive `float64`](spec--language--primitives--float64) — Normative specification for double-precision IEEE-754 floating-point scalars.
- [Primitive `bool`](spec--language--primitives--bool) — Normative specification for boolean truth scalars required by conditional control flow.
- [Primitive `char`](spec--language--primitives--char) — Normative specification for single-byte character scalars and escape literals.
- [Primitive `string`](spec--language--primitives--string) — Normative specification for immutable UTF-8 heap strings.
- [Primitive `tuple`](spec--language--primitives--tuple) — Normative specification for structural and dynamic heterogeneous tuples.
- [Primitive `void`](spec--language--primitives--void) — Normative specification for the zero-byte unit callable return type.
- [Primitive `array`](spec--language--primitives--array) — Normative specification for fixed-length homogeneous multidimensional heap arrays.
- [Static Type System](spec--language--types) — Defines widening matrices, binary promotion priority, subtyping, and variance.
- [Binder Type Resolver](spec--compilation--pipeline--binder--type_resolver) — Documents AST type resolution into canonical primitives and aliases.
- [Binder Type Checking](spec--compilation--pipeline--binder--type_checking) — Details literal inference, contextual narrowing, and operator type checking.
- [Runtime Value Model](spec--runtime--execution--value_model) — Specifies tagged 64-bit VM value storage.

### Used By / Referenced From
- [Language Specs Index](spec--language--README) — Links to this directory as one of the six normative language specification categories.
- [Language Architecture](architecture--language) — Summarizes the scalar-versus-reference primitive partition within the overall language pipeline.
- [Static Type System](spec--language--types) — Delegates concrete scalar bit widths, literal ranges, and type semantics to the primitives subtree.
- [Lexical Grammar](spec--language--lexical) — Connects reserved primitive keywords and literal tokenization to each primitive type's semantics.
- [Variables & Types Guide](guide--04_variables_and_types) — Directs tutorial readers here for exhaustive type ranges and storage semantics.
