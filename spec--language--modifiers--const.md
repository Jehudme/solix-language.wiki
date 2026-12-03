> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/modifiers/const.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Modifier: `const`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](../../../../../crates/solix-compilation/src/phases/parser/parser.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative contract for the `const` modifier (Immutability).

> [!NOTE]
> Category: **Immutability** | Permitted on: **Class fields, local variable declarations**

## 1. Syntax & Compatibility

```ebnf
modifier_list ::= "const" { modifier_kw } ;
```

* **Semantics:** Marks binding immutable after initialization; reassignment fails binding (`E02xx`).
* **Constraints:** Duplicate `const` on one declaration fails parsing (`DuplicateModifierOnDeclaration`); combining multiple access modifiers (`public private`) triggers `ConflictingVisibilityModifiers`.

## 2. Examples

```solix
`const int32 max_retries = 3;`
```

```solix
// Anti-Pattern -> invalid on destructor (~ClassName) or duplicated
// const const int32 duplicate_mod = 1;
```

---

## References

### Uses / Redirects To
- [Modifiers Index](spec--language--modifiers--README) — Parent modifiers overview.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic modifier diagnostics.

### Used By / Referenced From
- [Modifiers Index](spec--language--modifiers--README) — Modifiers table.
- [Declarations Index](spec--language--statements--declarations--README) — Declarations using modifiers.
