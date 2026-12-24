> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/compilation/pipeline/binder/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Semantic Binder Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/binder/binder.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/binder.rs) |
| **Last Verified** | `2026-12-23` |

## Summary

The Semantic Binder subsystem is Phase 4 of the Solix compilation pipeline, executing immediately after parsing via [`bind_context`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/binder.rs) (and its alias `bind`) on a mutable `CompilationContext`. It transforms a forest of syntactic `ProgramAst` trees into a verified, type-annotated semantic graph encapsulated in `BindingArtifacts` (`symbol_table`, `layouts`, `node_types`, `resolved_symbols`, and `monomorphized_classes`) and summarizes execution metrics in `BindingMetaData`.

Rather than performing a single fragile pass over source files, the binder decomposes semantic analysis into deterministic, ordered stages so forward references, cross-file inheritance, generic blueprint instantiation, and ABI layout calculation never depend on declaration order. First, [Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery) constructs the global `SymbolTable` outline, enforces root-package ownership (`E0326`), and validates imports and type aliases. Next, [Type Hierarchy](spec--compilation--pipeline--binder--type_hierarchy) resolves superclass and interface graphs, detects inheritance cycles (`E0204`, `E0323`), verifies `override` and `final` contracts, and computes field byte offsets and dispatch tables via [Class Layout](spec--compilation--pipeline--binder--layout).

> [!IMPORTANT]
> Between Pass 2 and Pass 3, the driver invokes [Call Normalization](spec--compilation--pipeline--binder--call_normalization) (`normalize_call_sites_with_symbols`) to rewrite call sites with default parameter expressions and variadic tuple bundles before [Type Checking](spec--compilation--pipeline--binder--type_checking) traverses method bodies. Skipping or reordering this step causes Pass 3 to see unbundled variadic arguments or missing trailing defaults.

Following call-site normalization, [Type Checking](spec--compilation--pipeline--binder--type_checking) walks every non-external AST with `TypeCheckingVisitor`, resolving expressions, checking `const` immutability (`E0210`) and return exhaustiveness (`E0212`), monomorphizing generic classes on demand, and populating `node_types` and `resolved_symbols` for IDE services. Finally, `bind_context` runs static field cycle detection (`validate_static_field_dependencies`, `E0319`), the [Visibility Audit](spec--compilation--pipeline--binder--visibility_audit) for `TargetKind::Library` exports (`E0328`), and entry-point `main` signature validation (`E0243`, `E0244`). Throughout all passes, syntactic `TypeAnnotation` nodes are lowered into canonical `solix_common::Type` values by the [Type Resolver](spec--compilation--pipeline--binder--type_resolver).

## Binder Execution Flow

```mermaid
flowchart TD
    In["CompilationContext (ProgramAst forest + visible_packages)"] --> P1["Pass 1: Symbol Discovery (SymbolTable, root ownership E0326, aliases, imports)"]
    P1 --> P2["Pass 2: Type Hierarchy & ClassLayout (inheritance cycles E0204/E0323, overrides, vtable/itable, field offsets >= 8)"]
    P2 --> Norm["Pre-Pass-3: Call Normalization (default args & variadic tuple bundling)"]
    Norm --> P3["Pass 3: TypeCheckingVisitor (expressions, const/return/dataflow, on-demand generic monomorphization)"]
    P3 --> Post1["Post-Pass: Static Field Cycle Detection (E0319)"]
    Post1 --> Post2["Post-Pass: Library Visibility Audit (E0328)"]
    Post2 --> Post3["Post-Pass: Entry-Point main Validation (E0243, E0244)"]
    Post3 --> Out["BindingArtifacts (symbol_table, layouts, node_types, resolved_symbols, monomorphized_classes)"]
    TR["Type Resolver (TypeAnnotation -> Type)"] -. "used across all passes" .-> P1
    TR -.-> P2
    TR -.-> P3
```

## Binder Passes & Submodules

| Component | Source Module | Purpose |
| :--- | :--- | :--- |
| [Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery) | `passes/pass1_symbol_discovery.rs` | Pass 1 global symbol outline, `E0326` root ownership, alias validation, and import resolution |
| [Type Resolver](spec--compilation--pipeline--binder--type_resolver) | `type_resolver.rs` | Lowers AST `TypeAnnotation` trees into canonical `solix_common::Type` descriptors |
| [Type Hierarchy](spec--compilation--pipeline--binder--type_hierarchy) | `passes/pass2_type_hierarchy.rs` | Pass 2 inheritance resolution, cycle detection, `override`/`final` rules, and interface conformance |
| [Class Layout](spec--compilation--pipeline--binder--layout) | `layout.rs` | `ClassLayout` field byte offsets (`>= 8`), ARC reference tracking, `vtable`, and `itable` slots |
| [Call Normalization](spec--compilation--pipeline--binder--call_normalization) | `call_normalizer.rs` | Pre-Pass-3 AST rewriting for default arguments and variadic `...` tuple bundling |
| [Type Checking](spec--compilation--pipeline--binder--type_checking) | `passes/pass3_type_checking.rs` | Pass 3 body traversal, expression typing, `::` vs `.` enforcement, and LSP span maps |
| [Visibility Audit](spec--compilation--pipeline--binder--visibility_audit) | `binder.rs` / `pass3_type_checking.rs` | Member access control (`E0208`, `E0209`), prelude auto-imports (`solix.core` exceptions, `Thread`, `Atomic`, `Mutex`, `ReadLock`, `WriteLock`, `ConditionVariable`, `Attribute`, `RetentionPolicy`, `AttributeTarget`, `Retention`, `Target`, `Repeatable`, `Requires`, `ConflictsWith`, `Conditional`, `InlineMode`, `JitMode`, `Keep`, `Inline`, `Jit`, `EntryPoint`, `Deprecated`, `Suppress`, `MustUse`, `Experimental`, `Generated`, `PrimitiveNumber`, `PrimitiveArray`, `PrimitiveNumberArray`), and `TargetKind::Library` private dependency leak checks (`E0328`) |
| [Warning Codes](spec--compilation--diagnostics--warning_codes) | `warnings.rs` / `attr_diagnostics.rs` | Non-fatal static analysis emitting `W01xx`–`W05xx` unused, correctness, performance, lifecycle, attribute, and narrowing warnings |
| [Attribute Annotations](spec--language--attributes--README) | `attributes.rs` / `conditional.rs` | Validates `Attribute` subclasses (including generic templates, marker bounds, and `AttributeTarget::BLOCK`), strips `@Conditional` declarations and blocks pre-binding, enforces `@Target`/`@Repeatable(min, max)`/`@Retention`/`@Requires<T>`/`@ConflictsWith<T>`, flattens meta-attributes, and populates `BindingArtifacts::resolved_attributes` (`E0340`–`E0353`) |

---

## References

### Uses / Redirects To
- [Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery) — Specifies Pass 1 global symbol registration, package ownership (`E0326`), alias cycle checking, and import resolution.
- [Type Resolver](spec--compilation--pipeline--binder--type_resolver) — Specifies how `TypeAnnotation` AST nodes are lowered into `solix_common::Type` descriptors across all binder passes.
- [Type Hierarchy](spec--compilation--pipeline--binder--type_hierarchy) — Specifies Pass 2 superclass and interface graph resolution, cycle detection (`E0204`, `E0323`), and override verification.
- [Class Layout](spec--compilation--pipeline--binder--layout) — Specifies `ClassLayout` memory layout, field offsets (`>= 8`), ARC reference offset lists, and `vtable`/`itable` construction.
- [Call Normalization](spec--compilation--pipeline--binder--call_normalization) — Specifies pre-Pass-3 default argument injection and variadic parameter bundling into `TupleCreation` nodes.
- [Type Checking](spec--compilation--pipeline--binder--type_checking) — Specifies Pass 3 `TypeCheckingVisitor` expression and statement validation, `::` vs `.` separation, and LSP span maps.
- [Visibility Audit](spec--compilation--pipeline--binder--visibility_audit) — Specifies member visibility enforcement (`E0208`, `E0209`) and `TargetKind::Library` private dependency leak auditing (`E0328`).
- [Static Type System](spec--language--types) — Defines the language-level type semantics enforced during binding.
- [Modifiers Index](spec--language--modifiers--README) — Defines visibility and inheritance modifiers validated by the binder.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Catalogs all `E0201`–`E0328` semantic diagnostics emitted by `BindingError`.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Positions the Semantic Binder as Phase 4 of the Solix compilation pipeline.
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Consumes `BindingArtifacts` produced by the semantic binder to optimize typed ASTs.
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Consumes `ClassLayout`, `SymbolTable`, and resolved symbols to emit `.slxb` bytecode.
- [LSP Intelligence](spec--toolchain--services--lsp--completion) — Queries `BindingArtifacts::node_types` and `BindingArtifacts::resolved_symbols` for hover and navigation.
