> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/modifiers/protected.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Modifier: `protected`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](../../../../../crates/solix-compilation/src/phases/parser/parser.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative contract for the `protected` modifier (Access Visibility).

> [!NOTE]
> Category: **Access Visibility** | Permitted on: **Class fields, methods, constructors**

## 1. Syntax & Compatibility

```ebnf
modifier_list ::= "protected" { modifier_kw } ;
```

* **Semantics:** Permits access within the declaring class and subclasses declared with `extends`.
* **Constraints:** Duplicate `protected` on one declaration fails parsing (`DuplicateModifierOnDeclaration`); combining multiple access modifiers (`public private`) triggers `ConflictingVisibilityModifiers`.

## 2. Examples

```solix
`protected void on_tick() {}`
```

```solix
// Anti-Pattern -> invalid on destructor (~ClassName) or duplicated
// protected protected int32 duplicate_mod = 1;
```

---

## References

### Uses / Redirects To
- [Modifiers Index](spec--language--modifiers--README) — Parent modifiers overview.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic modifier diagnostics.
- [Binder Visibility Audit](spec--compilation--pipeline--binder--visibility_audit) — Cross-package & member access checks.

### Used By / Referenced From
- [Modifiers Index](spec--language--modifiers--README) — Modifiers table.
- [Declarations Index](spec--language--statements--declarations--README) — Declarations using modifiers.
