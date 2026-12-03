> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Declarations Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Index of all 14 module, type, member, operator, generic, and local variable declarations in Solix.

## Declaration Forms

| Declaration | Valid Context |
| :--- | :--- |
| [Package Declaration](spec--language--statements--declarations--package) | Top of compilation unit (`package path.to.pkg;`) |
| [Import Declaration](spec--language--statements--declarations--import) | Top of compilation unit after `package` |
| [Extern Import Declaration](spec--language--statements--declarations--extern_import) | Top of compilation unit (`extern import ...;`) |
| [Type Alias Declaration](spec--language--statements--declarations--alias) | Top-level compilation unit (`alias Name = Type;`) |
| [Class Declaration](spec--language--statements--declarations--class) | Top-level compilation unit (`public`, `internal`, `abstract`, `final`, `extern`) |
| [Interface Declaration](spec--language--statements--declarations--interface) | Top-level compilation unit (`public`, `internal`, `extern`) |
| [Enum Declaration](spec--language--statements--declarations--enum) | Top-level compilation unit (`public`, `internal`) |
| [Field Declaration](spec--language--statements--declarations--field) | Inside `class` body (`public`, `protected`, `private`, `internal`, `static`, `const`, `weak`, `extern`) |
| [Method & Function Declaration](spec--language--statements--declarations--method) | Top-level free functions or inside `class` / `interface` |
| [Local Variable Declaration](spec--language--statements--declarations--variable) | Inside any statement block (`[const] Type name [= expr];`) |
| [Constructor Declaration](spec--language--statements--declarations--constructor) | Inside `class` body (`public`, `protected`, `private`, `internal`, `inline`, `extern`) |
| [Destructor Declaration](spec--language--statements--declarations--destructor) | Inside `class` body (`~ClassName() { ... }`, zero modifiers allowed) |
| [Operator Overload Declaration](spec--language--statements--declarations--operator) | Inside `class` body (`public`, `inline`) |
| [Generic Type & Method Parameters](spec--language--statements--declarations--generic) | `<TypeParam1, TypeParam2>` on `class`, `interface`, `alias`, `method` |

---

## References

### Uses / Redirects To
- [Package Declaration](spec--language--statements--declarations--package) — Top of compilation unit (`package path.to.pkg;`)
- [Import Declaration](spec--language--statements--declarations--import) — Top of compilation unit after `package`
- [Extern Import Declaration](spec--language--statements--declarations--extern_import) — Top of compilation unit (`extern import ...;`)
- [Type Alias Declaration](spec--language--statements--declarations--alias) — Top-level compilation unit (`alias Name = Type;`)
- [Class Declaration](spec--language--statements--declarations--class) — Top-level compilation unit (`public`, `internal`, `abstract`, `final`, `extern`)
- [Interface Declaration](spec--language--statements--declarations--interface) — Top-level compilation unit (`public`, `internal`, `extern`)
- [Enum Declaration](spec--language--statements--declarations--enum) — Top-level compilation unit (`public`, `internal`)
- [Field Declaration](spec--language--statements--declarations--field) — Inside `class` body (`public`, `protected`, `private`, `internal`, `static`, `const`, `weak`, `extern`)
- [Method & Function Declaration](spec--language--statements--declarations--method) — Top-level free functions or inside `class` / `interface`
- [Local Variable Declaration](spec--language--statements--declarations--variable) — Inside any statement block (`[const] Type name [= expr];`)
- [Constructor Declaration](spec--language--statements--declarations--constructor) — Inside `class` body (`public`, `protected`, `private`, `internal`, `inline`, `extern`)
- [Destructor Declaration](spec--language--statements--declarations--destructor) — Inside `class` body (`~ClassName() { ... }`, zero modifiers allowed)
- [Operator Overload Declaration](spec--language--statements--declarations--operator) — Inside `class` body (`public`, `inline`)
- [Generic Type & Method Parameters](spec--language--statements--declarations--generic) — `<TypeParam1, TypeParam2>` on `class`, `interface`, `alias`, `method`

### Used By / Referenced From
- [Statements Index](spec--language--statements--README) — Parent statements group.
- [Modifiers Index](spec--language--modifiers--README) — Qualifiers applied to declarations.
