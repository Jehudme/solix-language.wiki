> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/class.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Class Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines a nominal ARC heap-allocated reference type supporting single superclass inheritance (`extends`), multi-interface conformance (`implements`), fields, constructors, at most one destructor (`~Name()`), methods, and overloaded operators.

> [!NOTE]
> Permitted Context: **Top-level compilation unit (`public`, `internal`, `abstract`, `final`, `extern`)**

## 1. Syntax (EBNF)

```ebnf
class_decl ::= [modifiers] "class" ident [generic_params] ["extends" type] ["implements" type_list] "{" { class_member } "}" ;
```

## 2. Example

```solix
public class Counter {
    private int32 total;
    public Counter() { this.total = 0; }
}
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Modifiers Index](spec--language--modifiers--README) — Class modifiers (`public`, `internal`, `abstract`, `final`).
- [Field Declaration](spec--language--statements--declarations--field) — Class fields.
- [Method Declaration](spec--language--statements--declarations--method) — Instance/static methods.
- [Constructor Declaration](spec--language--statements--declarations--constructor) — Object initialization.
- [Destructor Declaration](spec--language--statements--declarations--destructor) — Deterministic cleanup.
- [Object Layout](spec--runtime--memory--object_layout) — Runtime instance field offsets.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
