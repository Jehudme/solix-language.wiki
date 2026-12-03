> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/alias.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Type Alias Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines a compile-time synonym (optionally generic) for an existing concrete or parameterized type; aliases are resolved transparently during binding and exported via `api_export`.

> [!NOTE]
> Permitted Context: **Top-level compilation unit (`alias Name = Type;`)**

## 1. Syntax (EBNF)

```ebnf
alias_decl ::= "alias" qualified_ident [ "<" ident_list ">" ] "=" type_annotation ";" ;
```

## 2. Example

```solix
alias IntList = solix::collections::List<int32>;
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Static Type System](spec--language--types) — Target type annotations.
- [API Export](spec--compilation--pipeline--emitter--api_export) — Preserves public aliases in `.slxast`.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
