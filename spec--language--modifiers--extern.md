> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/modifiers/extern.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Modifier: `extern`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](../../../../../crates/solix-compilation/src/phases/parser/parser.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative contract for the `extern` modifier (External Linkage).

> [!NOTE]
> Category: **External Linkage** | Permitted on: **Top-level `extern import`, classes, interfaces, fields, methods, constructors**

## 1. Syntax & Compatibility

```ebnf
modifier_list ::= "extern" { modifier_kw } ;
```

* **Semantics:** References externally provided modules or pre-bound signatures without emitting duplicate local definitions.
* **Constraints:** Duplicate `extern` on one declaration fails parsing (`DuplicateModifierOnDeclaration`); combining multiple access modifiers (`public private`) triggers `ConflictingVisibilityModifiers`.

## 2. Examples

```solix
`extern import solix.io.Console;`
```

```solix
// Anti-Pattern -> invalid on destructor (~ClassName) or duplicated
// extern extern int32 duplicate_mod = 1;
```

---

## References

### Uses / Redirects To
- [Modifiers Index](spec--language--modifiers--README) — Parent modifiers overview.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic modifier diagnostics.

### Used By / Referenced From
- [Modifiers Index](spec--language--modifiers--README) — Modifiers table.
- [Declarations Index](spec--language--statements--declarations--README) — Declarations using modifiers.
