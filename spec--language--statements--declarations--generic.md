> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/generic.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Generic Type & Method Parameters

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Parameterizes classes, interfaces, aliases, and methods over concrete type arguments. Compiler monomorphizer specializes concrete instantiations (`E0318` on invalid type arg counts or unbound constraints).

> [!NOTE]
> Permitted Context: **`<TypeParam1, TypeParam2>` on `class`, `interface`, `alias`, `method`**

## 1. Syntax (EBNF)

```ebnf
generic_params ::= "<" ident { "," ident } ">" ;
```

## 2. Example

```solix
public class Box<ValueType> {
    public ValueType item;
}
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Monomorphizer Pass](spec--compilation--pipeline--optimizer--monomorphizer) — Compile-time concrete specialization.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — `E0318` generic mismatch errors.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
