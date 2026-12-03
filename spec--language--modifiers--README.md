> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/modifiers/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Declaration & Member Modifiers Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](../../../../../crates/solix-compilation/src/phases/parser/parser.rs), [`crates/solix-common/src/bytecode/manifest.rs`](../../../../../crates/solix-common/src/bytecode/manifest.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Index of all 14 declaration, member visibility, inheritance, storage, ownership, optimization, and FFI modifiers in Solix.

> [!WARNING]
> Destructors (`~ClassName()`) permit **zero modifiers** (`validate_modifiers(&[], "destructor")`), and at most one visibility modifier (`public`, `protected`, `private`, `internal`) may appear on any single declaration.

## Modifiers Matrix

| Modifier | Category | Permitted Targets |
| :--- | :--- | :--- |
| [`public`](spec--language--modifiers--public) | Access Visibility | Free functions, classes, interfaces, enums, fields, methods, constructors, operators |
| [`private`](spec--language--modifiers--private) | Access Visibility | Class fields, methods, constructors |
| [`protected`](spec--language--modifiers--protected) | Access Visibility | Class fields, methods, constructors |
| [`internal`](spec--language--modifiers--internal) | Access Visibility | Free functions, classes, interfaces, enums, fields, methods, constructors |
| [`static`](spec--language--modifiers--static) | Lifetime & Dispatch | Fields, methods |
| [`const`](spec--language--modifiers--const) | Immutability | Class fields, local variable declarations |
| [`virtual`](spec--language--modifiers--virtual) | Dynamic Dispatch | Instance methods |
| [`override`](spec--language--modifiers--override) | Dynamic Dispatch | Instance methods |
| [`abstract`](spec--language--modifiers--abstract) | Inheritance Contract | Classes, class methods (bodyless) |
| [`final`](spec--language--modifiers--final) | Inheritance Lock | Classes, instance methods |
| [`inline`](spec--language--modifiers--inline) | Optimizer Hint | Free functions, methods, constructors, operators |
| [`extern`](spec--language--modifiers--extern) | External Linkage | Top-level `extern import`, classes, interfaces, fields, methods, constructors |
| [`weak`](spec--language--modifiers--weak) | ARC Ownership | Class instance fields |
| [`native`](spec--language--modifiers--native) | FFI Bridge | Free functions, class methods (bodyless `;`) |

---

## References

### Uses / Redirects To
- [Modifier `public`](spec--language--modifiers--public) — Access Visibility
- [Modifier `private`](spec--language--modifiers--private) — Access Visibility
- [Modifier `protected`](spec--language--modifiers--protected) — Access Visibility
- [Modifier `internal`](spec--language--modifiers--internal) — Access Visibility
- [Modifier `static`](spec--language--modifiers--static) — Lifetime & Dispatch
- [Modifier `const`](spec--language--modifiers--const) — Immutability
- [Modifier `virtual`](spec--language--modifiers--virtual) — Dynamic Dispatch
- [Modifier `override`](spec--language--modifiers--override) — Dynamic Dispatch
- [Modifier `abstract`](spec--language--modifiers--abstract) — Inheritance Contract
- [Modifier `final`](spec--language--modifiers--final) — Inheritance Lock
- [Modifier `inline`](spec--language--modifiers--inline) — Optimizer Hint
- [Modifier `extern`](spec--language--modifiers--extern) — External Linkage
- [Modifier `weak`](spec--language--modifiers--weak) — ARC Ownership
- [Modifier `native`](spec--language--modifiers--native) — FFI Bridge
- [Declarations Index](spec--language--statements--declarations--README) — Declarations accepting modifiers.
- [Binder Visibility Audit](spec--compilation--pipeline--binder--visibility_audit) — Compile-time visibility verification.

### Used By / Referenced From
- [Language Specs Index](spec--language--README) — Parent index.
- [Class Declaration](spec--language--statements--declarations--class) — Class modifiers.
- [Field Declaration](spec--language--statements--declarations--field) — Field modifiers.
- [Method Declaration](spec--language--statements--declarations--method) — Method modifiers.
- [Constructor Declaration](spec--language--statements--declarations--constructor) — Constructor modifiers.
