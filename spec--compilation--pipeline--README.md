> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/spec/compilation/pipeline/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compilation Pipeline Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/pipeline.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/pipeline.rs), [`crates/solix-compilation/src/phases/standard.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/standard.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The compilation pipeline in `crates/solix-compilation` executes an ordered sequence of `CompilationPhase` implementations against a shared `CompilationContext`. Rather than hardcoding a single monolithic driver, `CompilationPipeline` composes discrete stages—dependency resolution, lexical analysis, syntax parsing, semantic binding, AST inlining, bytecode emission, and bytecode optimization—into profile-specific execution chains tailored for release builds, debug and test builds, static verification, and language server analysis.

Every phase communicates exclusively through `CompilationContext`, reading upstream artifacts indexed by `source_id` (`u16`) and writing validated outputs or structured `CompilationDiagnostic` entries back into the context. When `CompilationPipeline::execute` runs, it times each phase into `CompilerTelemetry`, invokes `on_success` or `on_failure` lifecycle hooks to evaluate `PhaseDecision::Halt` versus `PhaseDecision::Continue`, and halts immediately when a critical stage fails so downstream passes never operate on corrupt state.

> [!NOTE]
> For the end-to-end architectural treatise covering crate boundaries, `#![forbid(unsafe_code)]` safety guarantees, and cross-domain interactions with the VM and CLI, see the [Compilation Architecture](architecture--compilation). For the configuration inputs that govern pipeline execution, see the [Inputs Index](spec--compilation--inputs--README).

## Pipeline Profiles

`CompilationPipeline` provides pre-configured constructors in [`pipeline.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/pipeline.rs) that assemble the exact phase ordering required by each consumer:

```mermaid
flowchart LR
    Src["Source Buffers & manifest.yaml"] --> Dep["Phase 0: DependencyResolutionPhase"]
    Src -. "lsp() / syntax_only()" .-> Lex["Phase 1: LexerPhase (Rayon)"]
    Dep --> Lex
    Lex --> Parse["Phase 2: ParserPhase (+ PackageResolver)"]
    Parse --> Bind["Phase 3: BinderPhase (Passes 1-3)"]
    Bind -- "check() / lsp() exit" --> OutCheck["BindingArtifacts & Diagnostics"]
    Bind -- "debug / test" --> Emit["Phase 5: EmitterPhase"]
    Bind -- "standard() / release" --> Inline["Phase 4: AstInlinerPhase"]
    Inline --> Emit
    Emit -- "debug / test exit" --> OutDebug[".slxb (+ optional .slxasm)"]
    Emit -- "standard() / release" --> Opt["Phase 6: BytecodeOptimizerPhase"]
    Opt --> OutRel["Optimized .slxb (+ SLXAST01)"]
```

| Profile Constructor | Target Consumer | Ordered Phase Sequence |
| :--- | :--- | :--- |
| `CompilationPipeline::standard()` | Release builds | `DependencyResolutionPhase` -> `LexerPhase` -> `ParserPhase` -> `BinderPhase` -> `AstInlinerPhase` -> `EmitterPhase` -> `BytecodeOptimizerPhase` |
| `CompilationPipeline::for_profile(BuildProfile::Debug \| Test)` | Debug & test builds | `DependencyResolutionPhase` -> `LexerPhase` -> `ParserPhase` -> `BinderPhase` -> `EmitterPhase` |
| `CompilationPipeline::check()` | `solix check` static verification | `DependencyResolutionPhase` -> `LexerPhase` -> `ParserPhase` -> `BinderPhase` |
| `CompilationPipeline::lsp()` | Language server diagnostics | `LexerPhase` -> `ParserPhase` -> `BinderPhase` |
| `CompilationPipeline::syntax_only()` | Syntax-only tooling | `LexerPhase` -> `ParserPhase` |
| `CompilationPipeline::lex_only()` | Token-stream inspection | `DependencyResolutionPhase` -> `LexerPhase` |

## Pipeline Phases & Sub-Pipelines

| Stage | Scope | Specification |
| :--- | :--- | :--- |
| **Dependency Resolution** | Resolves `dependency_specs`, `dependency_binaries`, and `PackageResolver` `import` packages; builds `visible_packages`; deserializes `SLXAPI01` Light-AST metadata | [dependency_resolution.md](spec--compilation--pipeline--dependency_resolution) |
| **Lexer** | Scans UTF-8 source buffers in parallel (`rayon`) into deterministic `Token` streams and `Span` coordinates (`E0000`, `E0011`–`E0018`) | [lexer.md](spec--compilation--pipeline--lexer) |
| **Parser** | Builds `ProgramAst` via recursive descent and precedence climbing, enforces modifier rules, and provides `parse_context_resilient` (`E0101`–`E0200`) | [parser.md](spec--compilation--pipeline--parser) |
| **AST Visitor** | Immutable recursive AST traversal (`AstVisitor` and `Visitable`) consumed by semantic type checking | [ast_visitor.md](spec--compilation--pipeline--ast_visitor) |
| **Binder** | Multi-pass symbol discovery, inheritance graph validation, type checking, memory layout, and visibility enforcement | [binder/README.md](spec--compilation--pipeline--binder--README) |
| **Optimizer** | AST inlining, generic monomorphization, bytecode peepholes, loop optimizations, escape analysis, and dead-code elimination | [optimizer/README.md](spec--compilation--pipeline--optimizer--README) |
| **Emitter** | 64-bit register VM bytecode generation, closure capture lowering, ARC insertion, exception tables, and `SLXAST01` export | [emitter/README.md](spec--compilation--pipeline--emitter--README) |

---

## References

### Uses / Redirects To
- [Dependency Resolution](spec--compilation--pipeline--dependency_resolution) — Specifies Phase 0 external package resolution, `visible_packages` construction, and `SLXAST01` header deserialization.
- [Lexer](spec--compilation--pipeline--lexer) — Specifies deterministic parallel tokenization, literal scanning rules, and `E0000`–`E0018` diagnostics.
- [Parser](spec--compilation--pipeline--parser) — Specifies recursive-descent AST construction, error synchronization, resilient LSP recovery, and `E0101`–`E0200` diagnostics.
- [AST Visitor](spec--compilation--pipeline--ast_visitor) — Specifies the `AstVisitor` and `Visitable` immutable AST traversal traits.
- [Binder Index](spec--compilation--pipeline--binder--README) — Indexes Passes 1–6 of semantic analysis, type checking, and memory layout computation.
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Indexes AST-level and bytecode-level optimization passes.
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Indexes register allocation, ARC lowering, exception tables, and binary emission.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation specification directory indexing all compiler subsystems.
- [Compilation Architecture](architecture--compilation) — Top-level architectural monograph describing how pipeline stages interlock.
- [Inputs Index](spec--compilation--inputs--README) — Documents `CompilationOptions`, `Span`/`Token`, and telemetry structures consumed and produced by the pipeline.
