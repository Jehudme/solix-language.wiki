> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/expressions/instanceof.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Instanceof Expression

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/expressions.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/expressions.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Evaluates at runtime (`bool`) whether an object reference implements `TargetType` interface or inherits from `TargetType` class.

## 1. Syntax (EBNF)

```ebnf
instanceof_expr ::= relational_expr "instanceof" type_annotation ;
```

## 2. Example

```solix
bool is_str_err = caught_err instanceof FormatException;
```

---

## References

### Uses / Redirects To
- [Expressions Index](spec--language--expressions--README) — Sibling expression forms.
- [Static Type System](spec--language--types) — Expression type checking rules.
- [Binder Type Checking](spec--compilation--pipeline--binder--type_checking) — Expression type verification.

### Used By / Referenced From
- [Expressions Index](spec--language--expressions--README) — Parent expressions group.
- [Expression Statement](spec--language--statements--expression_statement) — Evaluated inside statement blocks.
