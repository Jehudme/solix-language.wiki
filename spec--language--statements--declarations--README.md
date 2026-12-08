> **Documentation Snapshot:** Published for **Solix v3.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/spec/language/statements/declarations/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Declarations Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/statements/declarations.rs), [`crates/solix-compilation/src/phases/parser/statements/modules.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/statements/modules.rs), [`crates/solix-compilation/src/phases/parser/parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/parser.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

Solix organizes every named entity, namespace binding, type definition, class member, operator overload, generic blueprint, and local binding across `14` distinct declaration forms modeled in [`modules.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/statements/modules.rs), [`declarations.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/statements/declarations.rs), and [`control_flow.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-compilation/src/phases/parser/statements/control_flow.rs). Together these constructs divide cleanly into four structural tiers: compilation-unit module headers (`package`, `import`, `extern import`, `alias`), nominal type definitions (`class`, `interface`, `enum`), class and module members (`field`, `method`, `constructor`, `destructor`, `operator`), and parameterization or block-scoped bindings (`generic` parameters and local `variable` declarations).

Separating declarations by lexical context allows Solix to uphold unambiguous file structure, modular visibility boundaries, and deterministic memory layout without forward-header boilerplate. Top-level compilation units (`ProgramAst`) segregate the single optional `package` directive (`E0111`, `E0112`), preamble `import` / `extern import` directives (`E0113`), `alias` definitions, and top-level `Declaration` nodes (`class`, `interface`, `enum`, free `method` functions, and global `field` variables). Class bodies accept strictly `ClassMember` declarations (`field`, `method`, `constructor`, `destructor`, `operator`, and nested `class`, `interface`, `enum`), rejecting loose executable statements (`E0128`), while interface bodies accept only parameter/return signatures (`E0125`–`E0127`). Inside function and method blocks, only local `VariableDeclaration` statements are valid, blocking nested classes, interfaces, enums, methods, and operators (`E0114`–`E0116`, `E0118`, `E0119`, `E0123`).

> [!IMPORTANT]
> Every declaration modifier (`public`, `private`, `protected`, `internal`, `static`, `const`, `virtual`, `override`, `abstract`, `final`, `inline`, `extern`, `weak`, `native`) is checked against per-declaration allowlists in `ParserState::validate_modifiers` and semantic binder passes; consult [Modifiers Index](spec--language--modifiers--README) for the complete compatibility matrix.

Across compilation, declarations drive symbol discovery, type checking, library API export, and runtime layout construction. During parsing, `ParserState::parse_modifiers` collects leading qualifiers and rejects invalid modifier combinations (`E0172`–`E0175`, `E0185`, `E0196`–`E0200`). In semantic binding, Pass 1 ([Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery)) enforces root-package ownership (`E0326`), registers package namespaces and imports (`E0232`, `E0321`), validates type aliases (`E0230`, `E0231`), and captures generic blueprints; Pass 2 ([Type Hierarchy](spec--compilation--pipeline--binder--type_hierarchy)) computes superclass inheritance chains, `ClassLayout` field offsets, and vtable dispatch indices; Pass 3 ([Type Checking](spec--compilation--pipeline--binder--type_checking)) verifies member bodies, override signatures, and local variable initialization (`E0272`); and [API Export](spec--compilation--pipeline--emitter--api_export) serializes public declarations and aliases into `.slxast` payloads for downstream packages.

## Declaration Forms

| Declaration | Valid Context & Key Constraints |
| :--- | :--- |
| [Package Declaration](spec--language--statements--declarations--package) | First statement in compilation unit (`package path.to.pkg;`; at most once per file, zero modifiers, validated against `manifest.yaml` root package via `E0326`). |
| [Import Declaration](spec--language--statements--declarations--import) | Top of compilation unit before type/function declarations (`import pkg.Symbol [as LocalAlias];` or `import pkg.*;`; zero modifiers). |
| [Extern Import Declaration](spec--language--statements--declarations--extern_import) | Top of compilation unit before type/function declarations (`extern import pkg.Symbol;`; resolves precompiled `.slxast` dependencies on demand). |
| [Type Alias Declaration](spec--language--statements--declarations--alias) | Top-level compilation unit (`alias Name [<Params>] = TargetType;`; zero modifiers; resolved transparently without new runtime identity). |
| [Class Declaration](spec--language--statements--declarations--class) | Top-level compilation unit or nested inside a class (`public`, `internal`, `abstract`, `final`, `extern`; single `extends`, multiple `implements`). |
| [Interface Declaration](spec--language--statements--declarations--interface) | Top-level compilation unit or nested inside a class (`public`, `internal`, `extern`; multiple `extends`, signature-only methods). |
| [Enum Declaration](spec--language--statements--declarations--enum) | Top-level compilation unit or nested inside a class (`public`, `internal`; comma-separated variants with optional integer constants). |
| [Field Declaration](spec--language--statements--declarations--field) | Top-level global variable or inside `class` body (`public`, `protected`, `private`, `internal`, `static`, `const`, `weak`, `extern`). |
| [Method & Function Declaration](spec--language--statements--declarations--method) | Top-level free function or inside `class` / `interface` (`static`, `virtual`, `override`, `abstract`, `final`, `inline`, `native`, `extern`, visibility). |
| [Local Variable Declaration](spec--language--statements--declarations--variable) | Inside any executable statement block (`[const] Type name [= expr];`; forbidden as solitary branch/loop body via `E0120`). |
| [Constructor Declaration](spec--language--statements--declarations--constructor) | Inside `class` body (`public`, `protected`, `private`, `internal`, `inline`, `extern`; optional `: super(...)` chaining, no return type). |
| [Destructor Declaration](spec--language--statements--declarations--destructor) | Inside `class` body (`~ClassName() { ... }`; at most one per class, zero modifiers, zero parameters). |
| [Operator Overload Declaration](spec--language--statements--declarations--operator) | Inside `class` body (`public`, `inline`; overloads arithmetic, comparison, bitwise, increment/decrement, and index operators). |
| [Generic Type & Method Parameters](spec--language--statements--declarations--generic) | Parameter list `<ParamType : BoundOne + BoundTwo>` (or variadic `...`) on `class`, `interface`, `alias`, and `method` declarations. |

---

## References

### Uses / Redirects To
- [Package Declaration](spec--language--statements--declarations--package) — Specifies compilation-unit namespace declaration and root-package ownership enforcement (`E0326`).
- [Import Declaration](spec--language--statements--declarations--import) — Specifies lexical symbol and wildcard imports, `as` aliasing, and visibility rules.
- [Extern Import Declaration](spec--language--statements--declarations--extern_import) — Specifies on-demand external dependency resolution backed by precompiled `.slxast` metadata.
- [Type Alias Declaration](spec--language--statements--declarations--alias) — Specifies concrete and generic type synonyms, cycle checks (`E0230`), and API export behavior.
- [Class Declaration](spec--language--statements--declarations--class) — Specifies nominal ARC-managed reference classes, inheritance, and member layout.
- [Interface Declaration](spec--language--statements--declarations--interface) — Specifies polymorphic interface contracts and multi-interface inheritance.
- [Enum Declaration](spec--language--statements--declarations--enum) — Specifies nominal integer-backed enumeration types and variant access (`Enum::Variant`).
- [Field Declaration](spec--language--statements--declarations--field) — Specifies top-level global and class static/instance field storage and `weak` references.
- [Method & Function Declaration](spec--language--statements--declarations--method) — Specifies free functions, class/interface methods, dispatch modifiers, and default/variadic parameters.
- [Local Variable Declaration](spec--language--statements--declarations--variable) — Specifies block-scoped `[const]` variable bindings and definite-assignment rules.
- [Constructor Declaration](spec--language--statements--declarations--constructor) — Specifies object initialization, `: super(...)` chaining, and `@ctor` emission.
- [Destructor Declaration](spec--language--statements--declarations--destructor) — Specifies deterministic ARC teardown (`~ClassName()`) and destructor safety restrictions.
- [Operator Overload Declaration](spec--language--statements--declarations--operator) — Specifies class operator overloading (`@op_<token>`) and binary/unary signatures.
- [Generic Type & Method Parameters](spec--language--statements--declarations--generic) — Specifies bounded and variadic generic parameters and monomorphization blueprints.

### Used By / Referenced From
- [Statements Index](spec--language--statements--README) — Organizes declarations as one of Solix's three core statement families.
- [Modifiers Index](spec--language--modifiers--README) — Maps the `14` visibility, storage, dispatch, and FFI modifiers onto the declarations listed here.
- [Language Architecture](architecture--language) — References this index for the complete catalog of `14` Solix declaration constructs.
- [Classes & OOP Guide](guide--06_classes_and_oop) — Directs readers to this index for normative declaration rules.
