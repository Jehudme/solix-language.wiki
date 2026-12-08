> **Documentation Snapshot:** Published for **Solix v3.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/spec/language/modifiers/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Declaration & Member Modifiers Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/parser.rs), [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/statements/declarations.rs), [`crates/solix-compilation/src/phases/binder/binder.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/binder/binder.rs), [`crates/solix-common/src/bytecode/manifest.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-common/src/bytecode/manifest.rs) |
| **Last Verified** | `2026-12-04` |

## Summary

Solix governs encapsulation, storage duration, immutability, polymorphic dispatch, optimizer inlining, ARC reference ownership, and foreign function linkage through a unified set of `14` reserved declaration and member modifier keywords. Modifiers appear in any order immediately preceding a declaration and obey two universal structural invariants: no modifier may be duplicated on the same declaration (`E0172`), and at most one access visibility modifier from `{public, protected, private, internal}` may appear on any declaration (`E0173`).

This uniform prefix model separates syntactic parsing from target-specific and pairwise semantic validation cleanly. Each declaration kind enforces an exact allowlist of permitted modifiers (emitting `E0196`–`E0200`, `E0174`, `E0175`, `E0130`, `E0185`, or `E0275`–`E0281` on invalid placement), while semantic hierarchy checking rejects contradictory pairwise combinations (`E0274`) and invalid ownership constraints such as `weak` on non-reference fields (`E0229`).

> [!IMPORTANT]
> Destructors (`~ClassName()`) permit **zero modifiers** (`E0130` `InvalidDestructorModifier` on any modifier), and module directives (`package`, `import`, `alias`) reject all modifiers (`E0185`) except the single `extern` prefix on [`extern import`](spec--language--statements--declarations--extern_import).

> [!NOTE]
> **Compiler & Runtime Lowering:** Modifier allowlist enforcement and cross-package visibility auditing are detailed in the [Parser Pipeline Stage](spec--compilation--pipeline--parser), [Binder Type Hierarchy](spec--compilation--pipeline--binder--type_hierarchy), and [Visibility Audit](spec--compilation--pipeline--binder--visibility_audit). Static storage initialization, vtable dispatch, ARC weak-field nullification, AST inlining, and FFI dispatch are specified in [Static Layout](spec--compilation--pipeline--emitter--static_layout), [Objects & VTables](spec--runtime--execution--objects_and_vtables), [ARC Memory Management](spec--runtime--memory--arc), and [Native Registry](spec--runtime--execution--native_registry). For `manifest.yaml` dependency re-export visibility, see [Dependency Transitive Visibility](spec--compilation--project_config--visibility_rules).

## Modifiers Matrix

| Modifier | Category | Permitted Targets |
| :--- | :--- | :--- |
| [`public`](spec--language--modifiers--public) | Access Visibility | Free functions, classes, interfaces, enums, fields, methods, constructors, operators |
| [`private`](spec--language--modifiers--private) | Access Visibility | Class fields, methods, constructors |
| [`protected`](spec--language--modifiers--protected) | Access Visibility | Class fields, methods, constructors |
| [`internal`](spec--language--modifiers--internal) | Access Visibility | Free functions, classes, interfaces, enums, fields, methods, constructors |
| [`static`](spec--language--modifiers--static) | Lifetime & Dispatch | Fields (class and top-level), class methods |
| [`const`](spec--language--modifiers--const) | Immutability | Fields (class and top-level), local variable declarations |
| [`virtual`](spec--language--modifiers--virtual) | Dynamic Dispatch | Instance class methods |
| [`override`](spec--language--modifiers--override) | Dynamic Dispatch | Instance class methods |
| [`abstract`](spec--language--modifiers--abstract) | Inheritance Contract | Classes, bodyless instance class methods |
| [`final`](spec--language--modifiers--final) | Inheritance Lock | Classes, instance class methods |
| [`inline`](spec--language--modifiers--inline) | Optimizer Hint | Free functions, class methods, constructors, operators |
| [`extern`](spec--language--modifiers--extern) | External Linkage | Top-level `extern import`, classes, interfaces, fields, methods, constructors |
| [`weak`](spec--language--modifiers--weak) | ARC Ownership | Class instance fields of reference type |
| [`native`](spec--language--modifiers--native) | FFI Bridge | Free functions, bodyless class methods (`;`) |

## Pairwise Modifier Compatibility & Conflict Matrix

The table below catalogs every universal modifier invariant, target-placement rejection, and forbidden pairwise combination enforced by the compiler:

| Combination / Placement | Allowed? | Diagnostic Code | Rule & Rationale |
| :--- | :--- | :--- | :--- |
| Duplicate modifier (e.g., `public public`, `static static`) | Forbidden | `E0172` | Every modifier keyword may appear at most once per declaration (`DuplicateModifierOnDeclaration`). |
| Any two visibility modifiers (`public` / `protected` / `private` / `internal`) | Forbidden | `E0173` / `E0273` | A declaration has exactly one access visibility level (`ConflictingVisibilityModifiers`). |
| `private` + `virtual` or `private` + `override` | Forbidden | `E0274` | Private methods are invisible to subclasses and cannot participate in virtual dispatch (`ConflictingModifierCombination`). |
| `private` + `abstract` | Forbidden | `E0274` | Abstract methods must be visible to subclasses so they can be overridden. |
| `static` + `virtual`, `static` + `override`, or `static` + `abstract` | Forbidden | `E0274` | Static methods bind to the class type, not an instance receiver, so they cannot dispatch dynamically. |
| `abstract` + `virtual`, `abstract` + `inline`, `abstract` + `native`, or `abstract` + `extern` | Forbidden | `E0274` | Abstract methods are already implicitly polymorphic and bodyless (`abstract` on `interface` also emits `E0274`). |
| `native` + `abstract`, `virtual`, `override`, `inline`, `extern`, or generic `<T>` | Forbidden | `E0274` | Native FFI methods bind directly to a monomorphic C-ABI host symbol without virtual dispatch or inlining. |
| `final` + `abstract` (class or method) | Contradictory (Avoid) | `E0217` + `E0235` / `E0265` + `E0267` | Not blocked by `E0274` directly, but renders a class both un-instantiable (`E0217`) and un-extensible (`E0235`), and an abstract method un-overridable (`E0267`) yet required (`E0265`). |
| `final` + `override` (method) | **Allowed** | — | Implements an inherited `virtual`/`abstract` slot while sealing it against deeper overrides (`E0267`). |
| `weak` + non-reference field (scalar primitive or `enum`) | Forbidden | `E0229` | Weak references track ARC heap targets only (`InvalidWeakModifier`). |
| `static` on free function | Forbidden | `E0174` | Package-level functions are already static (`StaticOnFreeFunction`). |
| Visibility modifier on standalone top-level field | Forbidden | `E0175` | Standalone top-level fields do not accept visibility qualifiers (`StandaloneFieldWithAccessModifier`). |
| Disallowed modifier on `class` / `interface` / `enum` / free function / `operator` | Forbidden | `E0196` / `E0197` / `E0198` / `E0199` / `E0200` | Enforces each declaration kind's exact parser modifier allowlist (`Invalid*Modifier`). |
| Any modifier on destructor (`~ClassName()`) or module statement | Forbidden | `E0130` / `E0185` | Destructors accept zero modifiers; module directives accept only `extern` on `extern import`. |
| Non-`const` modifier on local variable | Forbidden | `E0117` | Local variables permit only `const` (`ModifierOnLocalVariable`). |

---

## References

### Uses / Redirects To
- [Modifier `public`](spec--language--modifiers--public) — Specifies unrestricted cross-package access visibility and public API export semantics.
- [Modifier `private`](spec--language--modifiers--private) — Specifies declaring-class-only encapsulation and member access enforcement (`E0208`).
- [Modifier `protected`](spec--language--modifiers--protected) — Specifies declaring-class and `extends`-subclass member accessibility (`E0209`).
- [Modifier `internal`](spec--language--modifiers--internal) — Specifies package-scoped accessibility hidden from external library consumers.
- [Modifier `static`](spec--language--modifiers--static) — Specifies class-namespace binding, `::` scope resolution, static storage, and initialization ordering.
- [Modifier `const`](spec--language--modifiers--const) — Specifies compile-time constant expression validation (`E0287`) and immutable binding enforcement (`E0210`).
- [Modifier `virtual`](spec--language--modifiers--virtual) — Specifies polymorphic dispatch and subclass overridability in class hierarchies.
- [Modifier `override`](spec--language--modifiers--override) — Specifies checked subclass reimplementation of `virtual`, `abstract`, or interface-declared methods.
- [Modifier `abstract`](spec--language--modifiers--abstract) — Specifies non-instantiable base classes and bodyless polymorphic method contracts.
- [Modifier `final`](spec--language--modifiers--final) — Specifies non-extensible classes and non-overridable instance methods.
- [Modifier `inline`](spec--language--modifiers--inline) — Specifies function, method, constructor, and operator inlining hints.
- [Modifier `extern`](spec--language--modifiers--extern) — Specifies bodiless external declarations and `extern import` statements.
- [Modifier `weak`](spec--language--modifiers--weak) — Specifies non-owning ARC weak reference fields that break strong reference cycles.
- [Modifier `native`](spec--language--modifiers--native) — Specifies FFI-backed bodiless function and method bindings.
- [Declarations Index](spec--language--statements--declarations--README) — Catalogs all fourteen module, type, member, and local declaration forms that accept modifiers.
- [Binder Visibility Audit](spec--compilation--pipeline--binder--visibility_audit) — Details compile-time member visibility checks and public-API private-dependency leak detection.

### Used By / Referenced From
- [Language Specs Index](spec--language--README) — Lists modifiers as one of the six primary normative subsections of the Solix language specification.
- [Language Architecture](architecture--language) — Integrates the fourteen modifiers into the end-to-end Solix language design treatise.
- [Class Declaration](spec--language--statements--declarations--class) — Delegates class-level modifier rules (`public`, `internal`, `abstract`, `final`, `extern`) to this category.
- [Field Declaration](spec--language--statements--declarations--field) — Delegates class and top-level field qualifier semantics (`public`, `protected`, `private`, `internal`, `static`, `const`, `weak`, `extern`) to this category.
- [Method & Function Declaration](spec--language--statements--declarations--method) — Delegates method and free-function visibility, dispatch, and linkage modifier rules to this category.
- [Constructor Declaration](spec--language--statements--declarations--constructor) — Delegates constructor visibility, `inline`, and `extern` rules to this category.
