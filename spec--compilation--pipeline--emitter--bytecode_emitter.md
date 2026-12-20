> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/spec/compilation/pipeline/emitter/bytecode_emitter.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Bytecode Emitter Driver (`emitter.rs`, `pipeline.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/emitter/pipeline.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/emitter/pipeline.rs), [`crates/solix-compilation/src/phases/emitter/emitter.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-compilation/src/phases/emitter/emitter.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The bytecode emitter driver (`pipeline.rs`) and expression/statement lowering engine (`emitter.rs`) form the central hub of Solix code generation. Together, they transform semantically bound and optimized `ProgramAst` units inside `CompilationContext` into a self-contained `BinaryProgram` packaged inside `EmissionArtifacts`, ready for serialization into the [SLXB binary format](spec--compilation--outputs--slxb_format).

Because Solix executes on a 64-bit register virtual machine rather than an operand stack, `Emitter<'ctx>` performs destination-driven lowering: callers may pass an explicit `target_reg` hint so expressions write directly into a target local variable or call-window slot, avoiding redundant `Mov` instructions. When no target register is supplied, `Emitter<'ctx>` allocates a scratch register via [RegisterAllocator](spec--compilation--pipeline--emitter--register_allocator) and returns it to the caller, which releases the temporary once consumed.

> [!IMPORTANT]
> `emit_context` enforces a strict pass order: it ensures binding artifacts exist, prunes dead AST declarations, constructs content-addressed external manglers, lays out static fields and Function ID `0` (`@init`), compiles class vtables and methods, emits top-level functions and synthesized lambdas, resolves the entry point, computes 1-based debug source coordinates, runs reachability and static linking, and finally serializes the `ExportManifest` and compressed AST.

Every emitted instruction is encoded as a fixed 8-byte word conforming to the [Runtime VM ISA](spec--runtime--execution--isa) and appended alongside an optional source `Span` so runtime traps and stack traces resolve accurately back to Solix source files.

## Pipeline Entrypoint & Emission Artifacts

The top-level entrypoint `emit_context(context: &mut CompilationContext) -> Result<EmissionArtifacts, EmissionError>` produces an `EmissionArtifacts` struct containing `functions_by_source: Vec<Vec<CompiledFunction>>` (partitioned by `source_id`) and `program: BinaryProgram`. If `context.binding_artifacts` is `None`, `emit_context` invokes `bind_context(context)` automatically before proceeding so semantic type maps (`node_types`), class layouts, and resolved call targets are guaranteed to be present.

Immediately after binding verification, `emit_context` calls `ast_dce::enforce_and_prune_ast(context)` to eliminate unreachable declarations when dead-code stripping is enabled. It then filters `context.options.dependency_binaries` against `context.visible_packages` (verifying SHA-256 digests when recorded) and constructs an `ExternalSymbolMangler` paired with the set of local package-qualified symbols. Next, `emit_context` scans all ASTs for static field declarations, assigns deterministic `VirtualHeap` slots in [StaticLayout](spec--compilation--pipeline--emitter--static_layout), and synthesizes module initializer `@init` at Function ID `0` using `synthesize_module_init_with_options`.

Following static initialization, the driver evaluates compile-time integer constant expressions for `enum` variants, assigns dense class `vtable_id`s and interface IDs, and lowers every class constructor, destructor, instance method, static method, and top-level function through `Emitter<'ctx>`. Class descriptors are translated into `CompiledClass` records via [compile_class_layout](spec--compilation--pipeline--emitter--object_model), and any lambda expressions encountered during function lowering are appended to `synthesized_lambdas` via [Closures Lowering](spec--compilation--pipeline--emitter--closures).

## Expression & Statement Lowering Contract

`Emitter<'ctx>` borrows mutable references to the active `CompiledFunction`, `RegisterAllocator`, and `ConstantPoolBuilder`, together with read-only views of `node_types`, `sources`, `static_layout`, `class_layouts`, `function_ids`, `direct_method_targets`, `resolved_call_targets`, `enum_variants`, `external_mangler`, and `import_aliases`. It also maintains per-function state: `finally_stack` for inlining active `finally` blocks along early exits, `non_null_locals` for locals initialized with guaranteed non-null references and never reassigned, and `unsafe_non_null_locals` for locals that may be reassigned or declared nullable.

When `emit_expression(&mut self, expr: &Expression, target_reg: Option<u16>)` lowers an expression, `resolve_dst(target_reg)` either reuses `target_reg` or allocates a fresh temporary register. Identifier lookups follow a deterministic resolution hierarchy: local variables in `RegisterAllocator` come first (returning `local_reg` directly when `target_reg` is `None`, or emitting `OpCode::Mov` when `dst != local_reg`), followed by first-class function references (`OpCode::PackClosure` with zero captures), local module static slots (`OpCode::GetStatic`), unresolved `Type::FunctionPointer` symbols (raising `E0312` `EmissionError::SymbolNotFound`), and finally external static symbols (`OpCode::GetStaticGlobal` with a mangled constant-pool string).

> [!WARNING]
> If an expression or compilation unit exceeds architectural bounds during lowering—such as more than `65,535` constants (`E0301`), more than `65,535` registers in a frame (`E0302`), more than `255` arguments in a single call window (`E0303`), a branch offset outside signed 32-bit range (`E0304`), or a function ID above the 16-bit direct-call limit (`E0311`)—`EmitterPhase` aborts and propagates the corresponding `EmissionError`.

All instructions emitted through `emit_instruction` are recorded into `CompiledFunction::instructions` together with source-map entries when a `Span` is provided. Reference-typed registers are registered in `CompiledFunction::reference_registers` via `track_reference_register`, keeping the sorted list exact for runtime [ARC insertion](spec--compilation--pipeline--emitter--arc_insertion) and frame unwinding.

## Debug Symbols, Reachability & Manifest Assembly

Once all functions and synthesized lambdas are collected into `BinaryProgram`, `emit_context` resolves `program.entry_point_id` and `program.entry_point_symbol` by matching `context.options.entry_point` (or defaulting to `main` / `::main`). If `target_kind` is `TargetKind::Executable` or `strip_dead_code` is active and no entry point is found, `emit_context` returns `E0310` (`EmissionError::MissingEntryPoint`).

Before static linking merges external dependency functions with separate source tables, `emit_context` precomputes newline byte offsets (`line_offsets_by_source`) once per source file and binary-searches each `source_map` entry's byte offset to populate 1-based `line` and `column` coordinates, while clamping open `local_variables` debug ranges (`end_pc == u32::MAX`) to `instructions.len() as u32`. When `context.options.debug_symbols` is `false`, both `source_map` and `local_variables` are cleared.

In the final assembly stage, `emit_context` invokes `reachability::apply_reachability_and_static_linking` (detailed in [Static Linker](spec--compilation--pipeline--emitter--static_linker)) to inline static dependencies or prune unreachable items. It then populates `program.export_manifest` and `program.exported_ast_bytes` via [API Export](spec--compilation--pipeline--emitter--api_export), sets target-kind and export-AST container flags, and returns the completed `EmissionArtifacts`.

---

## References

### Uses / Redirects To
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Provides the architectural overview of all twelve emitter submodules.
- [Register Allocator](spec--compilation--pipeline--emitter--register_allocator) — Specifies how `Emitter<'ctx>` allocates local variables, scratch temporaries, and contiguous call windows.
- [Constant Pool](spec--compilation--pipeline--emitter--constant_pool) — Explains how literal numbers and mangled symbol strings are deduplicated into `ConstantPool`.
- [Control Flow Lowering](spec--compilation--pipeline--emitter--control_flow) — Details how `Emitter<'ctx>` lowers statements, loops, and jump backpatching.
- [Object Model Lowering](spec--compilation--pipeline--emitter--object_model) — Documents class layout compilation, field access, arrays, tuples, and virtual dispatch.
- [Closures Lowering](spec--compilation--pipeline--emitter--closures) — Explains lambda capture analysis and `@lambda_<id>` function synthesis.
- [Static Layout](spec--compilation--pipeline--emitter--static_layout) — Specifies module static slot assignment and `@init` synthesis.
- [Static Linker](spec--compilation--pipeline--emitter--static_linker) — Details reachability pruning and static dependency merging run at the end of `emit_context`.
- [API Export](spec--compilation--pipeline--emitter--api_export) — Explains `ExportManifest` and compressed AST serialization.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Defines the binary container schema for `BinaryProgram`.
- [Runtime VM ISA](spec--runtime--execution--isa) — Defines the 64-bit opcodes emitted by `Emitter<'ctx>`.
- [Emission Errors](spec--compilation--diagnostics--emission_errors) — Catalogs `E0301`–`E0314` diagnostics returned by `emit_context`.

### Used By / Referenced From
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Lists this driver as the primary orchestration entrypoint of the emitter subsystem.
- [Pipeline Index](spec--compilation--pipeline--README) — Routes compilation from optimization into `emit_context`.
