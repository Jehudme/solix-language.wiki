> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/compilation/pipeline/optimizer/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Optimization Passes Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/optimizer/`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/optimizer) |
| **Last Verified** | `2026-12-23` |

## Summary

The Solix compiler organizes optimization across three coordinated stages of the compilation pipeline rather than a single monolithic pass. During semantic binding, [`GenericBlueprintRegistry`](spec--compilation--pipeline--optimizer--monomorphizer) instantiates concrete specializations of generic classes on demand so downstream layout, type checking, and bytecode emission operate exclusively on monomorphic types with known field offsets and vtable identifiers. Before bytecode emission begins, [`AstInlinerPhase`](spec--compilation--pipeline--optimizer--ast_inliner) expands eligible small functions, methods, and local lambdas at the AST level up to `CompilationOptions::inline_threshold`, while [`enforce_and_prune_ast`](spec--compilation--pipeline--optimizer--dead_code_elimination) validates executable entrypoints and strips unreachable local declarations when `strip_dead_code` is enabled.

After `EmitterPhase` lowers the typed AST into register-based virtual machine instructions, [`BytecodeOptimizerPhase`](spec--compilation--pipeline--optimizer--bytecode_optimizer) executes a multi-round optimization pipeline over each `CompiledFunction`. This post-emission stage begins with flow-sensitive [escape analysis and scalar replacement](spec--compilation--pipeline--optimizer--escape_analysis) (`apply_scalar_replacement` and `apply_arc_elision`) to eliminate non-escaping `POD` heap allocations (including typed `GetFieldI32`/`GetFieldF64`/`SetFieldI32`/`SetFieldF64` accesses and loops with disjoint exception handlers) and redundant `IncRef`/`DecRef` pairs—treating `CallCallable`, `CallSymbol`, `TailCallDirect`, `EqRef`/`NeqRef`, and `CallVirtualDirect` as escaping—then converges peephole, copy-propagation, superinstruction-fusion, and [loop optimization](spec--compilation--pipeline--optimizer--loop_optimization) passes alongside exact relative-branch and exception-table recalculation.

Pass activation and aggressiveness are governed by `CompilationOptions::optimization_level` (`0..=3`), `inline_threshold`, `bytecode_optimization`, and `strip_dead_code`. When compiling `executable` targets or running static linking, post-emission reachability in `reachability.rs` complements AST pruning by rewriting external calls to direct calls and compacting vtables across linked dependencies.

> [!NOTE]
> Preset defaults for `inline_threshold`, `bytecode_optimization`, and `strip_dead_code` across debug and release builds are defined in [Optimization Presets](spec--compilation--project_config--optimization_presets) and [Target Kinds](spec--compilation--project_config--target_kinds).

## Optimization Passes

| Pass | Phase Stage | Target |
| :--- | :--- | :--- |
| [Generic Blueprint Monomorphizer](spec--compilation--pipeline--optimizer--monomorphizer) | Binder (`GenericBlueprintRegistry`) | Specializes generic classes on demand and enforces `E0216`, `E0297`, and `E0318` |
| [AST Function & Method Inliner](spec--compilation--pipeline--optimizer--ast_inliner) | Pre-Emission AST (`AstInlinerPhase`) | Expands eligible bodies up to `CompilationOptions::inline_threshold`, preserves typed expression spans on guard-return ternaries, and logs inline decisions via `tracing` |
| [ARC Escape Analysis & Scalar Replacement](spec--compilation--pipeline--optimizer--escape_analysis) | Post-Emission Bytecode (`escape_analysis.rs`) | Performs `NoEscape` SRA on `POD` aggregates and elides paired `IncRef`/`DecRef` ops |
| [Bytecode Peephole Optimizer](spec--compilation--pipeline--optimizer--bytecode_optimizer) | Post-Emission Bytecode (`BytecodeOptimizerPhase`) | Executes post-link inlining (including `Throw`-safe callees), SROA, RLE with register promotion, dead-register-def elimination, CFG unreachable-block stripping, copy propagation, superinstruction fusion, `ModI32Imm`, and leaf inlining |
| [Loop Invariant Motion & Scalar Loop Specialization](spec--compilation--pipeline--optimizer--loop_optimization) | Post-Emission Bytecode (`bytecode_optimizer.rs`) | Rotates loops, hoists invariants, marks array fills, and flattens additive recursion |
| [AST & Bytecode Dead Code Elimination](spec--compilation--pipeline--optimizer--dead_code_elimination) | Pre-Emission & Static Linker (`ast_dce.rs`, `reachability.rs`) | Enforces `E0310` entrypoints, prunes unreachable declarations/functions, and remaps `AttributeMetadataTable` targets (`prune_dead_functions_post_opt`) |

---

## References

### Uses / Redirects To
- [Generic Blueprint Monomorphizer (`monomorphizer.rs`)](spec--compilation--pipeline--optimizer--monomorphizer) — Specifies on-demand generic class specialization, name mangling, bounds checking, and depth enforcement (`E0318`).
- [AST Function & Method Inliner (`ast_inliner.rs`)](spec--compilation--pipeline--optimizer--ast_inliner) — Specifies pre-emission AST inlining eligibility, guard-return flattening, `inline_threshold`, and `MAX_INLINE_DEPTH` bounds.
- [ARC Escape Analysis (`escape_analysis.rs`)](spec--compilation--pipeline--optimizer--escape_analysis) — Specifies `EscapeCategory` classification, scalar replacement of non-escaping `POD` objects, and ARC elision.
- [Bytecode Peephole Optimizer (`bytecode_optimizer.rs`)](spec--compilation--pipeline--optimizer--bytecode_optimizer) — Specifies convergent peephole optimization, superinstruction fusion, leaf inlining, tail-call lowering, and `old_pc_to_new_pc` remapping of `CompiledFunction::block_ranges` (refreshing Section 8 `AttributeTargetKind::Block` PC bounds).
- [Loop Invariant Motion & Scalar Loop Specialization](spec--compilation--pipeline--optimizer--loop_optimization) — Specifies loop rotation, loop-invariant constant hoisting, `ForLoopI32` array-fill marking, and additive recursion lowering.
- [AST & Bytecode Dead Code Elimination (`ast_dce.rs`, `reachability.rs`)](spec--compilation--pipeline--optimizer--dead_code_elimination) — Specifies entrypoint validation (`E0310`), AST reachability pruning, and static-linker bytecode compaction.
- [Optimization Presets](spec--compilation--project_config--optimization_presets) — Defines how optimization levels `0..=3` derive `inline_threshold` and `bytecode_optimization`.
- [Target Kinds](spec--compilation--project_config--target_kinds) — Defines how `executable` vs `library` targets derive `strip_dead_code` defaults.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Places `AstInlinerPhase` and `BytecodeOptimizerPhase` within the end-to-end compilation phase sequence.
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Documents `ast_dce.rs` and `reachability.rs` alongside bytecode emission and static linking.
- [Generics Guide](guide--10_generics) — Provides user-facing `.slx` examples of generic classes instantiated by the monomorphizer.
