> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/modifiers/inline.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Modifier: `inline`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](../../../../../crates/solix-compilation/src/phases/parser/parser.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative contract for the `inline` modifier (Optimizer Hint).

> [!NOTE]
> Category: **Optimizer Hint** | Permitted on: **Free functions, methods, constructors, operators**

## 1. Syntax & Compatibility

```ebnf
modifier_list ::= "inline" { modifier_kw } ;
```

* **Semantics:** Signals compiler `ast_inliner` to expand eligible bodies at call sites under optimization levels `>= 1`.
* **Constraints:** Duplicate `inline` on one declaration fails parsing (`DuplicateModifierOnDeclaration`); combining multiple access modifiers (`public private`) triggers `ConflictingVisibilityModifiers`.

## 2. Examples

```solix
`public inline int32 clamp_zero(int32 val) { return val < 0 ? 0 : val; }`
```

```solix
// Anti-Pattern -> invalid on destructor (~ClassName) or duplicated
// inline inline int32 duplicate_mod = 1;
```

---

## References

### Uses / Redirects To
- [Modifiers Index](spec--language--modifiers--README) — Parent modifiers overview.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic modifier diagnostics.
- [AST Inliner Optimizer](spec--compilation--pipeline--optimizer--ast_inliner) — Inlining heuristics and thresholds.

### Used By / Referenced From
- [Modifiers Index](spec--language--modifiers--README) — Modifiers table.
- [Declarations Index](spec--language--statements--declarations--README) — Declarations using modifiers.
