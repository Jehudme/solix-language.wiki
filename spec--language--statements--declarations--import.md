> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/import.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Import Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Brings classes, enums, interfaces, or free functions from another module or resolved dependency into lexical scope. Supports dot/colon paths, wildcard `.*`, and aliases (`as LocalAlias`).

> [!NOTE]
> Permitted Context: **Top of compilation unit after `package`**

## 1. Syntax (EBNF)

```ebnf
import_stmt ::= "import" ident { ("." | "::") ident } [ ("." | "::") "*" ] [ "as" ident ] ";" ;
```

## 2. Example

```solix
import solix.io.Console;
import solix.collections.List as ArrayList;
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Package Declaration](spec--language--statements--declarations--package) — Target package namespace.
- [Dependency Resolution Phase](spec--compilation--pipeline--dependency_resolution) — Resolves imported external symbols.
- [Visibility Rules](spec--compilation--project_config--visibility_rules) — Rejects `private` transitive leaks (`E0327`).

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
