> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/modifiers/weak.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Modifier: `weak`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](../../../../../crates/solix-compilation/src/phases/parser/parser.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative contract for the `weak` modifier (ARC Ownership).

> [!NOTE]
> Category: **ARC Ownership** | Permitted on: **Class instance fields**

## 1. Syntax & Compatibility

```ebnf
modifier_list ::= "weak" { modifier_kw } ;
```

* **Semantics:** Stores a non-owning reference that does not increment strong refcounts and automatically yields `null` if the target object is freed (`FLAG_WEAK`).
* **Constraints:** Duplicate `weak` on one declaration fails parsing (`DuplicateModifierOnDeclaration`); combining multiple access modifiers (`public private`) triggers `ConflictingVisibilityModifiers`.

## 2. Examples

```solix
`private weak Node parent_node;`
```

```solix
// Anti-Pattern -> invalid on destructor (~ClassName) or duplicated
// weak weak int32 duplicate_mod = 1;
```

---

## References

### Uses / Redirects To
- [Modifiers Index](spec--language--modifiers--README) — Parent modifiers overview.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic modifier diagnostics.
- [ARC Memory Model](spec--runtime--memory--arc) — Weak generation checks and zero-on-free.

### Used By / Referenced From
- [Modifiers Index](spec--language--modifiers--README) — Modifiers table.
- [Declarations Index](spec--language--statements--declarations--README) — Declarations using modifiers.
- [Memory & ARC Guide](guide--07_memory_and_arc) — Weak cycle-breaking showcase.
