> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/extern_import.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Extern Import Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Declares external-only dependency symbol import bound strictly against precompiled library AST metadata (`.slxast`) without re-compiling target sources.

> [!NOTE]
> Permitted Context: **Top of compilation unit (`extern import ...;`)**

## 1. Syntax (EBNF)

```ebnf
extern_import ::= "extern" "import" ident { ("." | "::") ident } [ ("." | "::") "*" ] [ "as" ident ] ";" ;
```

## 2. Example

```solix
extern import physics_lib.Body;
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Import Declaration](spec--language--statements--declarations--import) — Standard module import syntax.
- [Dependency Solver](spec--compilation--dependency_system--solver) — Version/profile dependency graph resolution.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
