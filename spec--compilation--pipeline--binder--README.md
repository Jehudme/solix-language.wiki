> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/binder/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Semantic Binder Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/binder/binder.rs`](../../../../../../crates/solix-compilation/src/phases/binder/binder.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Multi-pass semantic analyzer validating symbols, inheritance, types, generics, object layouts, overload resolution, and visibility invariants (`BindingArtifacts`).

## Binder Passes & Submodules

| Component | Purpose |
| :--- | :--- |
| [Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery) | Pass 1 global outline & `E0326` root ownership |
| [Type Hierarchy](spec--compilation--pipeline--binder--type_hierarchy) | Pass 2 `extends`, `implements`, `final` & `override` verification |
| [Type Checking](spec--compilation--pipeline--binder--type_checking) | Pass 3 body validation, returns, `::` vs `.` & span type maps |
| [Type Resolver](spec--compilation--pipeline--binder--type_resolver) | AST `TypeAnnotation` -> `Type` lowering |
| [Class Layout](spec--compilation--pipeline--binder--layout) | Field byte offsets & virtual/interface dispatch tables |
| [Call Normalization](spec--compilation--pipeline--binder--call_normalization) | Overload resolution & operator rewriting |
| [Visibility Audit](spec--compilation--pipeline--binder--visibility_audit) | Member visibility & transitive dependency privacy |

---

## References

### Uses / Redirects To
- [Pass 1: Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery) — Registers package namespaces, root ownership (`E0326`), classes, interfaces, enums, aliase
- [Pass 2: Inheritance & Type Hierarchy Verification](spec--compilation--pipeline--binder--type_hierarchy) — Resolves superclass inheritance (`extends`), checks cycles (`E0204`), enforces `final` inh
- [Pass 3: Expression & Statement Type Checking](spec--compilation--pipeline--binder--type_checking) — Type-checks all method bodies, populates `node_types` and `resolved_symbols` for LSP hover
- [Type Annotation Resolver (`type_resolver.rs`)](spec--compilation--pipeline--binder--type_resolver) — Converts syntactic `TypeAnnotation` ASTs into canonical `solix_common::Type` descriptors, 
- [Object Field & VTable Layout Computation (`layout.rs`)](spec--compilation--pipeline--binder--layout) — Computes inherited class field offsets, ARC reference bitmasks (`reference_fields`), `vtab
- [Overload & Operator Call Normalization (`call_normalizer.rs`)](spec--compilation--pipeline--binder--call_normalization) — Resolves overloaded methods/constructors and lowers overloaded class operators to concrete
- [Visibility & Package Leak Audit](spec--compilation--pipeline--binder--visibility_audit) — Enforces `public`/`protected`/`private`/`internal` member access rules (`E0208`, `E0209`) 
- [Static Type System](spec--language--types) — Language type semantics.
- [Modifiers Index](spec--language--modifiers--README) — Visibility & inheritance qualifiers.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — `E0201`–`E0328` diagnostics.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Phase 4 of compilation.
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Consumes bound `BindingArtifacts`.
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Consumes layouts and resolved symbols.
- [LSP Intelligence](spec--toolchain--services--lsp--completion) — Reads `node_types` & `resolved_symbols`.
