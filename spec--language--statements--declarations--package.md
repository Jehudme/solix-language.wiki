> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/package.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Package Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Declares the owning package namespace for every symbol in the file. Library and root packages are validated against `manifest.yaml` root package ownership (`E0321`, `E0326`).

> [!NOTE]
> Permitted Context: **Top of compilation unit (`package path.to.pkg;`)**

## 1. Syntax (EBNF)

```ebnf
package_stmt ::= "package" ident { ("." | "::") ident } ";" ;
```

## 2. Example

```solix
package my_app.core;
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Package name ownership rules.
- [Import Declaration](spec--language--statements--declarations--import) — Consuming package namespaces.
- [Binder Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery) — Registers module symbol paths.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
