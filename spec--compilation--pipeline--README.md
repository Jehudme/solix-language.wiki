> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compilation Pipeline Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/pipeline.rs`](../../../../../crates/solix-compilation/src/pipeline.rs), [`crates/solix-compilation/src/phases/`](../../../../../crates/solix-compilation/src/phases/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies the ordered compilation phases executed by `CompilationPipeline::standard()`, `for_profile()`, `check()`, and `lsp()`.

## Pipeline Profiles

* **`standard()` (`Release`):** `DependencyResolution` -> `Lexer` -> `Parser` -> `Binder` -> `AstInliner` -> `Emitter` -> `BytecodeOptimizer`
* **`for_profile(Debug | Test)`:** `DependencyResolution` -> `Lexer` -> `Parser` -> `Binder` -> `Emitter`
* **`check()`:** `DependencyResolution` -> `Lexer` -> `Parser` -> `Binder`
* **`lsp()`:** `Lexer` -> `Parser` -> `Binder`

## Pipeline Phases & Sub-Pipelines

| Stage | Scope | Link |
| :--- | :--- | :--- |
| **Dependency Resolution** | Resolves `import` / `extern import` & precompiled `.slxast` | [dependency_resolution.md](spec--compilation--pipeline--dependency_resolution) |
| **Lexer** | Tokenizes UTF-8 sources into `Token` spans (`E0000`–`E0018`) | [lexer.md](spec--compilation--pipeline--lexer) |
| **Parser** | Recursive-descent AST construction + resilient recovery (`E0101`–`E0200`) | [parser.md](spec--compilation--pipeline--parser) |
| **AST Visitor** | Mutable/immutable AST traversal framework | [ast_visitor.md](spec--compilation--pipeline--ast_visitor) |
| **Binder** | Symbol discovery, type hierarchy, type checking, layout & visibility | [binder/README.md](spec--compilation--pipeline--binder--README) |
| **Optimizer** | AST inlining, generic monomorphization, bytecode peepholes, loops, escape & DCE | [optimizer/README.md](spec--compilation--pipeline--optimizer--README) |
| **Emitter** | 64-bit register bytecode, closures, ARC, exceptions & API export | [emitter/README.md](spec--compilation--pipeline--emitter--README) |

---

## References

### Uses / Redirects To
- [Dependency Resolution](spec--compilation--pipeline--dependency_resolution) — Phase 1 external package resolution.
- [Lexer](spec--compilation--pipeline--lexer) — Phase 2 tokenization.
- [Parser](spec--compilation--pipeline--parser) — Phase 3 AST construction.
- [AST Visitor](spec--compilation--pipeline--ast_visitor) — AST traversal abstraction.
- [Binder Index](spec--compilation--pipeline--binder--README) — Phase 4 semantic analysis & layout.
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — AST & bytecode optimizations.
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Register VM bytecode generation.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain.
- [Compilation Architecture](architecture--compilation) — Parent domain architecture.
- [Inputs Index](spec--compilation--inputs--README) — Inputs driving the pipeline.
