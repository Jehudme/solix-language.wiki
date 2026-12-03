> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/optimizer/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Optimization Passes Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/optimizer/`](../../../../../../crates/solix-compilation/src/phases/optimizer/) |
| **Last Verified** | `2026-12-03` |

## Summary
Indexes AST-level and bytecode-level optimization passes executed under `optimization_level >= 1` and executable release builds.

## Optimization Passes

| Pass | Phase Stage | Target |
| :--- | :--- | :--- |
| [AST Inliner](spec--compilation--pipeline--optimizer--ast_inliner) | Pre-Emission AST | Expands eligible bodies up to `inline_threshold` |
| [Monomorphizer](spec--compilation--pipeline--optimizer--monomorphizer) | Binder / Pre-Emission | Specializes generic classes & methods |
| [Bytecode Optimizer](spec--compilation--pipeline--optimizer--bytecode_optimizer) | Post-Emission Bytecode | Peepholes, jump threading & modulo magic |
| [Loop Optimization](spec--compilation--pipeline--optimizer--loop_optimization) | Bytecode Optimizer | LICM & additive recursion lowering |
| [Escape Analysis](spec--compilation--pipeline--optimizer--escape_analysis) | Pre/Post-Emission | `FLAG_MOVE` & elided ARC refcount traffic |
| [Dead Code Elimination](spec--compilation--pipeline--optimizer--dead_code_elimination) | Emission Reachability | Strips unreachable declarations on executables |

---

## References

### Uses / Redirects To
- [AST Function & Method Inliner (`ast_inliner.rs`)](spec--compilation--pipeline--optimizer--ast_inliner) — Inlines small/eligible functions marked `inline` or below `CompilationOptions::inline_thre
- [Generic Blueprint Monomorphizer (`monomorphizer.rs`)](spec--compilation--pipeline--optimizer--monomorphizer) — Instantiates specialized concrete classes and methods from generic templates (`<Type>`) on
- [Bytecode Peephole Optimizer (`bytecode_optimizer.rs`)](spec--compilation--pipeline--optimizer--bytecode_optimizer) — Executes constant folding, dead jump threading, register copy propagation, post-LICM `AddB
- [Loop Invariant Motion & Scalar Loop Specialization](spec--compilation--pipeline--optimizer--loop_optimization) — Hoists loop-invariant computations, flattens binary additive self-recursion into accumulat
- [ARC Escape Analysis (`escape_analysis.rs`)](spec--compilation--pipeline--optimizer--escape_analysis) — Identifies non-escaping local temporaries and ownership transfers (`FLAG_MOVE`) to elimina
- [AST & Bytecode Dead Code Elimination (`ast_dce.rs`, `reachability.rs`)](spec--compilation--pipeline--optimizer--dead_code_elimination) — Prunes unreferenced classes, static globals, methods, and unreachable functions when compi
- [Optimization Presets](spec--compilation--project_config--optimization_presets) — Controls pass activation (`0..=3`).
- [Target Kinds](spec--compilation--project_config--target_kinds) — Determines `strip_dead_code` defaults.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Standard compilation pipeline.
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Emits optimized bytecode streams.
- [Generics Guide](guide--10_generics) — Monomorphization showcase.
