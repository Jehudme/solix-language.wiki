> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/ast_visitor.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# AST Visitor Framework (`AstVisitor`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/parser/visitor.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Provides structured AST traversal traits used across semantic analysis, generic call normalization, AST inlining, and AST dead-code elimination.

## Phase Contract
* Provides structured AST traversal traits used across semantic analysis, generic call normalization, AST inlining, and AST dead-code elimination.

---

## References

### Uses / Redirects To
- [Pipeline Index](spec--compilation--pipeline--README) — Parent compiler pipeline.
- [Parser Phase](spec--compilation--pipeline--parser) — AST producer.
- [AST Inliner](spec--compilation--pipeline--optimizer--ast_inliner) — Rewrites inlined calls via AST traversal.
- [Dead Code Elimination](spec--compilation--pipeline--optimizer--dead_code_elimination) — Walks reachable AST nodes.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Shared AST traversal.
- [Parser Phase](spec--compilation--pipeline--parser) — Source AST module.
