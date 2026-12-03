> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/enum.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Enum Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines a fixed nominal set of named variants (`EnumName::Variant`). Variants resolve via scope operator `::` and are valid compile-time constants in `switch` cases (`E0322` on non-exhaustive match if unchecked).

> [!NOTE]
> Permitted Context: **Top-level compilation unit (`public`, `internal`)**

## 1. Syntax (EBNF)

```ebnf
enum_decl ::= [modifiers] "enum" ident "{" ident [ "=" literal ] { "," ident [ "=" literal ] } "}" ;
```

## 2. Example

```solix
public enum Direction { North, East, South, West }
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Switch Statement](spec--language--statements--control_flow--switch) — Constant variant branching.
- [Scope Resolution](spec--language--expressions--scope_resolution) — `Direction::North` lookup.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
