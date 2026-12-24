> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/compilation/pipeline/emitter/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Bytecode Emitter Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/emitter/`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter) |
| **Last Verified** | `2026-12-23` |

## Summary

The bytecode emitter is the final code-generation stage of the Solix compiler, transforming semantically bound and optimized ASTs into fixed 8-byte 64-bit register virtual machine bytecode packaged inside a [`BinaryProgram`](spec--compilation--outputs--slxb_format). Rather than emitting stack-machine instructions that require repeated operand pushing and popping, Solix targets a register-based ISA where every function operates on a private frame of 16-bit virtual registers, enabling direct expression destination targeting, compact instruction encoding, and deterministic automatic reference counting (ARC).

Execution begins in the [Bytecode Emitter Driver](spec--compilation--pipeline--emitter--bytecode_emitter), which orchestrates dead-code pruning, static memory partitioning (collecting static declarations from local compilation units only), module `@init` synthesis, class vtable/itable compilation (skipping external non-prelude non-generic interfaces), function body lowering, constant pool finalization, debug source-map calculation, static dependency linking, and public API export serialization. As each function body is lowered, the driver coordinates specialized subsystems for [Sliding Register Allocation](spec--compilation--pipeline--emitter--register_allocator), [Constant Pool Deduplication](spec--compilation--pipeline--emitter--constant_pool), [Control Flow & Loop Lowering](spec--compilation--pipeline--emitter--control_flow), [Object Model Lowering](spec--compilation--pipeline--emitter--object_model), and [Closure & Lambda Lowering](spec--compilation--pipeline--emitter--closures).

> [!NOTE]
> All emitted instructions target the 64-bit fixed-width instruction words defined in the [Runtime VM ISA](spec--runtime--execution--isa), and every compile-time capacity limit—such as constant pool overflow (`E0301`), frame register overflow (`E0302`), call argument overflow (`E0303`), 32-bit jump offset overflow (`E0304`), and 16-bit direct-call function IDs (`E0311`)—is documented in [Emission Diagnostics](spec--compilation--diagnostics--emission_errors).

Cross-cutting runtime guarantees are woven directly into the emission pass rather than deferred to post-processing. The emitter tracks reference-typed registers in `CompiledFunction::reference_registers`, inserts deterministic retain/release pairs through [Deterministic ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion) (including discarded overloaded `Unary`/`Binary` statement results), lowers class binary/unary/subscript (`[]`) operator overloads via `CallDirect` or verified `CallExtern` while preserving `EqRef`/`NeqRef` for unoverloaded external classes, records zero-cost unwind ranges via [Zero-Cost Exception Handler Tables](spec--compilation--pipeline--emitter--exception_tables), and mangles external package references with content-addressed SHA-256 digests in the [Content-Addressed External Mangler](spec--compilation--pipeline--emitter--external_mangler).

## Emitter Modules

| Module | Responsibility |
| :--- | :--- |
| [Bytecode Emitter Driver](spec--compilation--pipeline--emitter--bytecode_emitter) | Top-level `emit_context` orchestration, `Emitter<'ctx>` expression lowering, and `BinaryProgram` assembly |
| [Closures Lowering](spec--compilation--pipeline--emitter--closures) | Free-variable capture analysis, `@lambda_<id>` synthesis, and `PackClosure` / `UnpackCaptures` emission |
| [Control Flow Lowering](spec--compilation--pipeline--emitter--control_flow) | Structured branches, loops, single-pass jump backpatching, and non-local exit ARC cleanup |
| [Object Model Lowering](spec--compilation--pipeline--emitter--object_model) | `CompiledClass` vtable/itable compilation, `weak` fields, tuples, typed arrays, and virtual dispatch |
| [Static Layout](spec--compilation--pipeline--emitter--static_layout) | Module `VirtualHeap` static slot assignment and `@init` (Function ID `0`) synthesis |
| [Register Allocator](spec--compilation--pipeline--emitter--register_allocator) | 16-bit per-frame virtual register allocation, scratch recycling, and contiguous call windows |
| [Constant Pool](spec--compilation--pipeline--emitter--constant_pool) | Deduplicated `i64`, bit-exact `f64`, and UTF-8 `String` literal pool management |
| [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion) | Deterministic `IncRef` / `DecRef` placement across assignments, overwrites, block-expression ownership transfers, and scope exits |
| [Exception Tables](spec--compilation--pipeline--emitter--exception_tables) | Sorted `[try_start, try_end) -> handler_pc` `ExceptionHandlerEntry` emission |
| [External Mangler](spec--compilation--pipeline--emitter--external_mangler) | `<pkg>#<sha256_16>` content-addressed symbol mangling for dynamic dependencies |
| [Static Linker](spec--compilation--pipeline--emitter--static_linker) | Reachability pruning, standalone static dependency merging, `tracing::debug!` pruning metrics, and `AttributeMetadataTable` target relocation into unified `.slxb` v1.3 modules |
| [API Export](spec--compilation--pipeline--emitter--api_export) | Section 6 `ExportManifest` (including `attributes`), Section 7 compressed `ProgramAst` (`SLXAST01`), and Section 8 `AttributeMetadataTable` serialization |

---

## References

### Uses / Redirects To
- [Bytecode Emitter Driver](spec--compilation--pipeline--emitter--bytecode_emitter) — Explains `emit_context` pass ordering, `Emitter<'ctx>` destination-driven expression lowering, and `BinaryProgram` construction.
- [Closures Lowering](spec--compilation--pipeline--emitter--closures) — Specifies AST free-variable capture analysis, `@lambda_<id>` function synthesis, and `PackClosure` / `UnpackCaptures` emission.
- [Control Flow Lowering](spec--compilation--pipeline--emitter--control_flow) — Details `LoopContext` tracking, signed 32-bit jump backpatching, `finally` inlining, lexical ARC drops on `break`/`continue`/`return`, and `BlockRangeEntry` recording for attributed `{ ... }` blocks (`block_index_by_span`).
- [Object Model Lowering](spec--compilation--pipeline--emitter--object_model) — Documents `compile_class_layout`, vtable/itable generation, `FLAG_WEAK` field access, `AllocArray`, and `AllocTuple`.
- [Static Layout](spec--compilation--pipeline--emitter--static_layout) — Describes deterministic static slot allocation and `@init` module initializer synthesis.
- [Register Allocator](spec--compilation--pipeline--emitter--register_allocator) — Specifies lexical scope register binding, `BTreeSet` scratch recycling, and contiguous call window reservation.
- [Constant Pool](spec--compilation--pipeline--emitter--constant_pool) — Documents `ConstantPoolBuilder` deduplication for `i64`, `f64`, and UTF-8 strings within the 16-bit index limit.
- [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion) — Explains deterministic `IncRef` and `DecRef` placement rules for reference-counted values.
- [Exception Tables](spec--compilation--pipeline--emitter--exception_tables) — Details zero-cost exception handler table construction and `finally` block stack unwinding.
- [External Mangler](spec--compilation--pipeline--emitter--external_mangler) — Specifies `<pkg>#<sha256_16>::<Symbol>` external link operand formatting, prelude symbol exclusion (`is_builtin_prelude_symbol`), and `CallExtern` dispatch for leaf external classes.
- [Static Linker](spec--compilation--pipeline--emitter--static_linker) — Documents reachability analysis and static dependency merging into standalone binaries.
- [API Export](spec--compilation--pipeline--emitter--api_export) — Explains `ExportManifest` and compressed AST metadata serialization for downstream consumers.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Defines the binary container layout produced by the emitter pipeline.
- [Runtime VM ISA](spec--runtime--execution--isa) — Defines the 64-bit instruction formats (`Format A/B/C/Call`) targeted by the emitter.
- [Emission Errors](spec--compilation--diagnostics--emission_errors) — Catalogs `E0301`–`E0314` and `E9001` diagnostics raised during emission.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Positions the bytecode emitter as the final compilation phase following semantic binding and optimization.
- [Runtime Loader](spec--runtime--loader--binary_loader) — Consumes the emitted `BinaryProgram` and `.slxb` sections for verification and execution.
