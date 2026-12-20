> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/spec/language/statements/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Statements Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/mod.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/parser/statements/mod.rs), [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/parser/statements/declarations.rs), [`crates/solix-compilation/src/phases/parser/statements/modules.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/parser/statements/modules.rs), [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

Solix models all syntactic constructs above individual expressions through three coordinated statement families rooted in [`ProgramAst`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/parser/statements/mod.rs) and the [`Statement`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/parser/statements/mod.rs) enumeration: top-level and block-level **declarations** ([Declarations Index](spec--language--statements--declarations--README)), side-effecting **expression statements** ([Expression Statement](spec--language--statements--expression_statement)), and structured **control-flow statements** ([Control Flow Index](spec--language--statements--control_flow--README)). Every parsed statement node carries a byte-offset `Span` bound to its originating `source_id`, giving downstream compiler stages exact coordinates for multi-file diagnostics, IDE navigation, and bytecode program-counter line tables.

This tripartite separation reflects Solix's strict structural boundary between declarative module headers and executable imperative blocks. Unlike scripting languages that execute top-level statements imperatively in file order, Solix rejects bare executable statements, naked blocks, and unenclosed variable bindings at the top level of a compilation unit (`E0195`, `E0175`). Instead, a compilation unit opens with an optional `package` namespace directive, zero or more `import` or `extern import` bindings, and top-level `alias` or nominal/member declarations (`class`, `interface`, `enum`, free functions, and global fields), while execution enters strictly through a validated `main` function or configured entrypoint. Inside class bodies, only member declarations are valid (`E0128` rejects bare statements directly in a class), whereas inside callable bodies only block-scoped `Statement` nodes—control-flow constructs, local `VariableDeclaration` bindings, and side-effecting `ExpressionStatement` forms—are permitted (`E0114`, `E0115`, `E0116`, `E0123`).

> [!IMPORTANT]
> Cross-cutting grammar invariants and name-resolution precedence across files and scopes are defined in [Language Architecture](architecture--language) and enforced mechanically during [Parser Pipeline Stage](spec--compilation--pipeline--parser) and [Binder Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery).

Across the compilation pipeline, the three statement families interact cleanly from parsing through bytecode lowering. During parsing, [`ParserState`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/parser/parser.rs) separates module preamble directives from top-level declarations in `parse_program` and dispatches block statements in `parse_statement_in_block`, using panic-mode synchronization (`synchronize`, `synchronize_in_block`) and Levenshtein fuzzy keyword matching (`E0158`) to recover cleanly from syntax errors. Semantic binding then populates global symbol tables and `ClassLayout` vtables across Passes 1 and 2, validates statement semantics—such as definite local initialization (`E0272`), branch reachability (`E0271`), and side-effect requirements on expression statements (`E0324`)—in Pass 3 ([Binder Type Checking](spec--compilation--pipeline--binder--type_checking)), and lowers executable statements into register-based VM instructions with deterministic ARC `DecRef` cleanup across every normal and unwinding exit path ([ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion)).

## Statement Groups

| Group / Leaf | Scope | Link |
| :--- | :--- | :--- |
| **Expression Statement** | Side-effecting or allocating expression evaluation terminated by `;` (`E0324` on pure expressions) | [expression_statement.md](spec--language--statements--expression_statement) |
| **Declarations** | Module headers (`package`, `import`, `extern_import`), `alias`, nominal types (`class`, `interface`, `enum`), `generic` parameters, class/module members (`field`, `method`, `constructor`, `destructor`, `operator`), and block-scoped `variable` bindings | [declarations/README.md](spec--language--statements--declarations--README) |
| **Control Flow** | Lexical `block`, branches (`if`, `else`, `switch`), loops (`for`, `while`, `do_while`, `break`, `continue`), `return`, exceptions (`try`, `catch`, `finally`, `throw`), `assertion`, and `exit` | [control_flow/README.md](spec--language--statements--control_flow--README) |

---

## References

### Uses / Redirects To
- [Expression Statement](spec--language--statements--expression_statement) — Specifies standalone side-effecting expression evaluation, `E0324` purity checks, and temporary ARC release lowering.
- [Declarations Index](spec--language--statements--declarations--README) — Indexes all 14 module, nominal type, member, generic, and local variable declarations in Solix.
- [Control Flow Index](spec--language--statements--control_flow--README) — Indexes all 16 branching, looping, jump, exception-handling, assertion, and termination statements.
- [Parser Pipeline Stage](spec--compilation--pipeline--parser) — Documents how `ParserState` constructs `ProgramAst` and `Statement` trees and recovers from syntax faults.
- [Binder Type Checking](spec--compilation--pipeline--binder--type_checking) — Details Pass 3 traversal over statements, definite assignment tracking, and reachability checks.

### Used By / Referenced From
- [Language Specs Index](spec--language--README) — References this category as the primary index of Solix's statement syntax and semantics.
- [Language Architecture](architecture--language) — Organizes Solix's statement AST families around this top-level directory.
- [Parser Pipeline Stage](spec--compilation--pipeline--parser) — Targets the AST statement nodes cataloged under this hierarchy.
- [Expression Statement](spec--language--statements--expression_statement) — Belongs to this parent statement group.
- [Declarations Index](spec--language--statements--declarations--README) — Subcategory grouping all 14 declaration forms under statements.
- [Control Flow Index](spec--language--statements--control_flow--README) — Subcategory grouping all 16 structured control-flow statements.
