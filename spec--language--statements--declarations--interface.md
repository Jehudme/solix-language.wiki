> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/interface.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Interface Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines a pure abstract behavioral contract implemented by classes via `implements`. Interface methods are dispatched at runtime through compiled itables (`CallInterface`).

> [!NOTE]
> Permitted Context: **Top-level compilation unit (`public`, `internal`, `extern`)**

## 1. Syntax (EBNF)

```ebnf
interface_decl ::= [modifiers] "interface" ident [generic_params] "{" { method_sig } "}" ;
```

## 2. Example

```solix
public interface IDrawable {
    void draw();
}
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Class Declaration](spec--language--statements--declarations--class) — Class conformance via `implements`.
- [Method Declaration](spec--language--statements--declarations--method) — Interface method signatures.
- [Objects & VTables](spec--runtime--execution--objects_and_vtables) — Itable interface dispatch mechanics.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
