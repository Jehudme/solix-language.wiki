> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/binder/symbol_discovery.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Pass 1: Symbol Discovery

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/binder/passes/pass1_symbol_discovery.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Registers package namespaces, root ownership (`E0326`), classes, interfaces, enums, aliases, fields, methods, constructors, destructors, and operators into `SymbolTable`.

## Semantic Contract
* Registers package namespaces, root ownership (`E0326`), classes, interfaces, enums, aliases, fields, methods, constructors, destructors, and operators into `SymbolTable`.

---

## References

### Uses / Redirects To
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic failure codes.

### Used By / Referenced From
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
