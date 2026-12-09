> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/solixlib/core/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Core Types & Exceptions Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/core/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/core) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix.core` package forms the foundational layer of the Solix Standard Library (`solixlib`), supplying the primitive numeric utilities, immutable and mutable text representations, null-safe and typed-outcome wrappers, behavioral interfaces, and standard exception hierarchy that every higher-level module builds upon. Because `solix.core` sits at the root of the standard library dependency graph, its types are imported throughout `solix.collections`, `solix.io`, `solix.json`, `solix.compress`, `solix.crypto`, `solix.math`, `solix.net`, `solix.system`, and `solix.time`.

Architecturally, `solix.core` separates pure Solix bytecode abstractions from native FFI-backed operations. Higher-level containers such as `Optional<T>`, `Result<T, E>`, `StringBuilder`, the five core behavioral interfaces (`IStringable`, `IHashable`, `IEquatable<T>`, `IComparable<T>`, `ICloneable<T>`), and the 25-class `Exception` hierarchy execute entirely in managed Solix bytecode under deterministic Automatic Reference Counting (ARC). By contrast, `Primitives` and `String` delegate performance-critical bitwise intrinsics, IEEE-754 bit-casting, UTF-8 transcoding, locale-independent case folding, numeric parsing, and `std::format`-style template interpolation to the Rust companion library `__native_solixlib` (`solixlib_native`).

> [!NOTE]
> Native callbacks declared with `private static native` in `Primitives.slx` and `String.slx` bind at runtime into [`string_prim.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/natives/solixlib_native/src/string_prim.rs) through the C-ABI registration table described in [Native Companion (`__native_solixlib`)](spec--solixlib--packaging--native_companion).

## Module Types

| Spec | Primary Declarations | Backing Model | Description |
| :--- | :--- | :--- | :--- |
| [`primitives`](spec--solixlib--core--primitives) | `Primitives`, type aliases (`int`, `long`, `short`, `byte`, `ubyte`, `ushort`, `uint`, `ulong`, `float`, `double`) | Hybrid (Pure Solix + `__native_solixlib`) | Numeric range constants, IEEE-754 special values and raw bit conversions, 32/64-bit bitwise intrinsics, generic hashing fallback, and ASCII character classification utilities. |
| [`string`](spec--solixlib--core--string) | `String` | Hybrid (Pure Solix + `__native_solixlib`) | Immutable UTF-8 string wrapper implementing all five core interfaces, providing slicing, searching, replacement, splitting, parsing, UTF-8 byte conversion, `C++`-style formatting (`E0331`), and operator overloads. |
| [`string_builder`](spec--solixlib--core--string_builder) | `StringBuilder` | Pure Solix | Mutable `char[]`-backed text accumulator with exponential capacity growth up to `1073741824` characters, fluent `append` chaining, in-place `insert`/`delete_range`/`replace`/`reverse`, and `IStringable` conversion. |
| [`optional`](spec--solixlib--core--optional) | `Optional<T>` | Pure Solix | Null-safe single-value container distinguishing present values from empty states, supporting factory constructors (`of`, `empty`, `of_nullable`), checked accessors, fallback suppliers, and functional `if_present`/`filter` combinators. |
| [`result`](spec--solixlib--core--result) | `Result<T, E>` | Pure Solix | Typed success-or-failure outcome container pairing `ok_value` and `error_value` fields with `ok`/`err` factories, state predicates, and checked or fallback unwrapping. |
| [`interfaces`](spec--solixlib--core--interfaces) | `IStringable`, `IHashable`, `IEquatable<T>`, `IComparable<T>`, `ICloneable<T>` | Pure Solix | Five foundational behavioral contracts governing stringification, 32-bit hashing, structural equality, total ordering, and object cloning across `solixlib`. |
| [`exceptions`](spec--solixlib--core--exceptions) | `Exception` and 24 concrete subclasses | Pure Solix | Root `Exception` class with `message` and causal `cause` chaining, branching into unchecked `RuntimeException` types, checked `IOException` hierarchy, and domain errors (`TimeoutException`, `SecurityException`, `CryptoException`, `ProcessException`). |

---

## References

### Uses / Redirects To
- [`primitives`](spec--solixlib--core--primitives) — Documents the `Primitives` utility class, primitive type aliases, IEEE-754 constants, bitwise intrinsics, and character helpers.
- [`string`](spec--solixlib--core--string) — Documents the immutable `String` class, its native-backed formatting and parsing methods, operator overloads, and `E0331` diagnostics.
- [`string_builder`](spec--solixlib--core--string_builder) — Documents the mutable `StringBuilder` buffer, capacity growth strategy, and in-place editing operations.
- [`optional`](spec--solixlib--core--optional) — Documents the generic `Optional<T>` container, factory methods, and functional combinators.
- [`result`](spec--solixlib--core--result) — Documents the generic `Result<T, E>` outcome type and unwrapping contracts.
- [`interfaces`](spec--solixlib--core--interfaces) — Documents the five core behavioral interfaces (`IStringable`, `IHashable`, `IEquatable<T>`, `IComparable<T>`, `ICloneable<T>`).
- [`exceptions`](spec--solixlib--core--exceptions) — Documents the `Exception` base class and all 24 concrete standard exception subclasses.
- [Native Companion (`__native_solixlib`)](spec--solixlib--packaging--native_companion) — Explains the Rust `cdylib` FFI boundary backing native methods in `Primitives` and `String`.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Lists `solix.core` as the foundational package domain of the standard library.
- [Collections Index](spec--solixlib--collections--README) — Depends on `solix.core` interfaces, `Optional<T>`, and runtime exceptions across all 16 collection types.
- [Error Handling Guide](guide--08_error_handling) — Demonstrates `try`/`catch`/`finally` control flow using `solix.core.Exception` and `IllegalArgumentException`.
