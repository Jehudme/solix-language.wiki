> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/language/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Language Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/tokens.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/tokens.rs), [`crates/solix-common/src/types.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/types.rs), [`crates/solix-compilation/src/phases/lexing/lexer.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/lexing/lexer.rs), [`crates/solix-compilation/src/phases/parser/parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/parser.rs), [`crates/solix-compilation/src/phases/binder/type_resolver.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/binder/type_resolver.rs) |
| **Last Verified** | `2026-12-24` |

## Summary

The `docs/spec/language/` hierarchy defines the complete user-facing normative specification of the Solix programming language, spanning character-level lexical tokens, the static nominal and structural type system, all `16` built-in primitive types, `14` orthogonal declaration and member modifiers, top-level and local statement forms, and `21` value-producing expressions. For a high-level architectural narrative tying these language constructs to compilation and VM execution, consult the [Language Architecture](architecture--language) monograph.

Solix designs its surface grammar around explicit compilation-unit boundaries, unambiguous operator separation, and deterministic memory lifetimes. Every `.slx` source file declares an optional `package` namespace, ordered `import` and `extern import` directives, and explicit type or package-level declarations without bare top-level statements. Namespace-qualified type paths, static members, and enum variants always use `::`, whereas instance fields, properties, and method calls use `.`. Heap-allocated object references are managed deterministically by Automatic Reference Counting (ARC) paired with `weak` non-owning fields and parameterless `~ClassName()` destructors, while numeric, boolean, and character scalars remain non-nullable value types copied by value.

> [!NOTE]
> **Compiler & Runtime Lowering:** Every specification in `docs/spec/language/` defines strictly the observable Solix language contract (grammar, static typing, evaluation order, diagnostics, and ARC lifetime guarantees). For compiler front-end passes, AST lowering, monomorphization, and bytecode generation, see the [Compilation Pipeline Index](spec--compilation--pipeline--README); for register value encoding, vtable dispatch, ARC heap management, and VM traps, see the [Runtime Specification Index](spec--runtime--README).

> [!TIP]
> Readers learning Solix idioms before consulting formal contracts can start with the [Hello World Tutorial](guide--03_hello_world) and [Variables & Types Guide](guide--04_variables_and_types).

## Language Categories

| Category | Scope | Entrypoint |
| :--- | :--- | :--- |
| **Lexical Grammar** | UTF-8 BOM handling, whitespace, comments, ASCII identifiers, `58` reserved keywords, contextual identifiers, numeric/char/string literals, operators, delimiters, and `E0000`–`E0018` / `E0150`–`E0153` diagnostics | [lexical.md](spec--language--lexical) |
| **Static Type System** | EBNF type annotations, `::` vs `.` path rules, value vs ARC reference categories, subtyping, variance, lossless widening chains, binary promotion, and contextual literal narrowing | [types.md](spec--language--types) |
| **Primitives** | All `16` built-in primitive types (`int8`..`int64`, `uint8`..`uint64`, `float32`, `float64`, `bool`, `char`, `string`, `tuple`, `void`, `array`) | [primitives/README.md](spec--language--primitives--README) |
| **Modifiers** | All `14` orthogonal visibility, storage, ARC ownership, polymorphic dispatch, inlining, and FFI qualifiers plus pairwise compatibility matrix | [modifiers/README.md](spec--language--modifiers--README) |
| **Statements** | Expression statements, `14` top-level/member/local declaration forms, and `16` structured control-flow statements | [statements/README.md](spec--language--statements--README) |
| **Expressions** | `15`-tier operator precedence table, primary expressions, casts, `instanceof`, `sizeof`, `default`, member/static calls, arrays, function pointers, and lambdas | [expressions/README.md](spec--language--expressions--README) |
| **Attributes** | Declarative `@Attr(...)` metadata annotations, generic templates & marker bounds, meta-attributes (`@Retention`, `@Target`, `@Repeatable`, `@Requires<T>`, `@ConflictsWith<T>`), built-in hints/diagnostics, constant validation (`E0340`–`E0353`), and runtime reflection queries | [attributes/README.md](spec--language--attributes--README) |

---

## References

### Uses / Redirects To
- [Lexical Grammar](spec--language--lexical) — Specifies the UTF-8 character stream, comments, identifiers, keyword table, literal forms, operators, and lexical diagnostics.
- [Static Type System](spec--language--types) — Specifies type annotation syntax, nominal and structural type categories, subtyping, variance, widening, and coercions.
- [Primitives Index](spec--language--primitives--README) — Indexes all 16 built-in scalar value, unit, and heap reference primitive types.
- [Modifiers Index](spec--language--modifiers--README) — Indexes all 14 orthogonal visibility, storage, ownership, dispatch, inlining, and FFI modifiers.
- [Statements Index](spec--language--statements--README) — Indexes expression statements, declaration forms, and structured control-flow statements.
- [Expressions Index](spec--language--expressions--README) — Indexes all 21 value-producing expression forms and the 15-tier operator precedence ladder.
- [Attributes](spec--language--attributes--README) — Specifies declarative `@Attr(...)` annotations, `solix.core.Attribute`, generics, meta-attributes, built-ins, validation errors, and retention semantics.
- [Language Architecture](architecture--language) — Provides the end-to-end architectural treatise connecting the language surface to compiler phases and VM execution.
- [Compilation Pipeline Index](spec--compilation--pipeline--README) — Documents lexing, parsing, semantic binding, optimization, and bytecode emission internals.
- [Runtime Specification Index](spec--runtime--README) — Documents VM execution, ISA opcodes, ARC heap management, unwinding, and runtime traps.

### Used By / Referenced From
- [Language Architecture](architecture--language) — Delegates formal per-construct syntax, modifier matrices, and type rules to this specification hierarchy.
- [Specifications Hub](spec--README) — Links the language domain alongside compilation, runtime, toolchain, standard library, and CI/CD specifications.
- [Lexical Grammar](spec--language--lexical) — Belongs to this category as the foundational terminal-token specification.
- [Static Type System](spec--language--types) — Belongs to this category as the foundational static typing specification.
- [Primitives Index](spec--language--primitives--README) — Serves as a child category under this language specification index.
- [Modifiers Index](spec--language--modifiers--README) — Serves as a child category under this language specification index.
- [Statements Index](spec--language--statements--README) — Serves as a child category under this language specification index.
- [Expressions Index](spec--language--expressions--README) — Serves as a child category under this language specification index.
- [Attributes](spec--language--attributes--README) — Belongs to this category as the normative attribute annotation specification.
