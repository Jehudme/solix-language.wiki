> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/lexer.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Lexical Analysis Phase (`LexerPhase`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/lexing/` |
| **Last Verified** | `2026-12-03` |

## Summary
Scans normalized UTF-8 buffers into `Vec<Token>` + spans, handling hex/binary/octal/float numbers, escapes, comments, and reporting `E0000` / `E0011`–`E0018` diagnostics cleanly.

## Phase Contract
* Scans normalized UTF-8 buffers into `Vec<Token>` + spans, handling hex/binary/octal/float numbers, escapes, comments, and reporting `E0000` / `E0011`–`E0018` diagnostics cleanly.

---

## References

### Uses / Redirects To
- [Pipeline Index](spec--compilation--pipeline--README) — Parent compiler pipeline.
- [Spans & Tokens](spec--compilation--inputs--spans_and_tokens) — Token & Span representation.
- [Language Lexical Spec](spec--language--lexical) — Token grammar rules.
- [Lexer Errors](spec--compilation--diagnostics--lexer_errors) — `E0000`–`E0018` diagnostics.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Phase 2.
- [Parser Phase](spec--compilation--pipeline--parser) — Consumes token stream.
- [LSP Semantic Tokens](spec--toolchain--services--lsp--semantic_tokens) — Maps tokens to IDE highlights.
