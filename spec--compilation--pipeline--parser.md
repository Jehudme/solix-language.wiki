> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/parser.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Syntax Parsing & Recovery Phase (`ParserPhase`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/parser/parser.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Parses `ProgramAst` via recursive descent + Pratt operator precedence, validates per-declaration modifiers, enforces top-level `package`/`import`/`class` ordering, and supports `parse_context_resilient` for multi-error LSP recovery (`E0101`–`E0200`).

## Phase Contract
* Parses `ProgramAst` via recursive descent + Pratt operator precedence, validates per-declaration modifiers, enforces top-level `package`/`import`/`class` ordering, and supports `parse_context_resilient` for multi-error LSP recovery (`E0101`–`E0200`).

---

## References

### Uses / Redirects To
- [Pipeline Index](spec--compilation--pipeline--README) — Parent compiler pipeline.
- [Lexer Phase](spec--compilation--pipeline--lexer) — Token producer.
- [AST Visitor](spec--compilation--pipeline--ast_visitor) — Traverses produced AST.
- [Statements Index](spec--language--statements--README) — Statement AST forms.
- [Expressions Index](spec--language--expressions--README) — Expression AST forms.
- [Parser Errors](spec--compilation--diagnostics--parser_errors) — `E0101`–`E0200` diagnostics.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Phase 3.
- [Binder Index](spec--compilation--pipeline--binder--README) — Semantic consumer.
