> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/core/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Core Types & Exceptions Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/core/`](../../../../../libraries/solixlib/src/core/) |
| **Last Verified** | `2026-12-03` |

## Summary
Core primitives helpers, `String`, `StringBuilder`, `Optional`, `Result`, common traits, and exception hierarchy (`solix.core`).

## Module Types

| Spec | Description |
| :--- | :--- |
| [primitives](spec--solixlib--core--primitives) | Static `Primitives` conversion & formatting helpers. |
| [string](spec--solixlib--core--string) | Immutable UTF-8 `String` class & formatting API. |
| [string_builder](spec--solixlib--core--string_builder) | Mutable `StringBuilder` accumulator. |
| [optional](spec--solixlib--core--optional) | Null-safe `Optional<ItemType>` container. |
| [result](spec--solixlib--core--result) | Typed `Result<ValueType, ErrorType>` outcome container. |
| [interfaces](spec--solixlib--core--interfaces) | `IStringable`, `IHashable`, `IEquatable`, `IComparable`, `ICloneable`. |
| [exceptions](spec--solixlib--core--exceptions) | Base `Exception` and 24 concrete standard exception subclasses. |

---

## References

### Uses / Redirects To
- [primitives](spec--solixlib--core--primitives) — Static `Primitives` conversion & formatting helpers.
- [string](spec--solixlib--core--string) — Immutable UTF-8 `String` class & formatting API.
- [string_builder](spec--solixlib--core--string_builder) — Mutable `StringBuilder` accumulator.
- [optional](spec--solixlib--core--optional) — Null-safe `Optional<ItemType>` container.
- [result](spec--solixlib--core--result) — Typed `Result<ValueType, ErrorType>` outcome container.
- [interfaces](spec--solixlib--core--interfaces) — `IStringable`, `IHashable`, `IEquatable`, `IComparable`, `ICloneable`.
- [exceptions](spec--solixlib--core--exceptions) — Base `Exception` and 24 concrete standard exception subclasses.
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Native `__native_solixlib` backing boundary.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent stdlib tree.
- [Collections Index](spec--solixlib--collections--README) — Implements core interfaces & `Optional`.
- [Error Handling Guide](guide--08_error_handling) — `try`/`catch` showcase.
