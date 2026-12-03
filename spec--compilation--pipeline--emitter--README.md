> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/emitter/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Bytecode Emitter Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/emitter/`](../../../../../../crates/solix-compilation/src/phases/emitter/) |
| **Last Verified** | `2026-12-03` |

## Summary
Lowers bound & optimized ASTs into fixed 8-byte 64-bit Register VM bytecode (`BinaryProgram`), metadata, and API exports.

## Emitter Modules

| Module | Responsibility |
| :--- | :--- |
| [Bytecode Emitter Driver](spec--compilation--pipeline--emitter--bytecode_emitter) | Top-level emission pipeline |
| [Closures Lowering](spec--compilation--pipeline--emitter--closures) | Lambdas & `PackClosure`/`UnpackCaptures` |
| [Control Flow Lowering](spec--compilation--pipeline--emitter--control_flow) | Branches, loops & lexical scope drops |
| [Object Model Lowering](spec--compilation--pipeline--emitter--object_model) | Objects, `weak` fields & virtual dispatch |
| [Static Layout](spec--compilation--pipeline--emitter--static_layout) | Static slot indices & `@init` synthesis |
| [Register Allocator](spec--compilation--pipeline--emitter--register_allocator) | 64-bit register windows & ref bitmasks |
| [Constant Pool](spec--compilation--pipeline--emitter--constant_pool) | Deduplicated `i64`/`f64`/`string` literals |
| [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion) | Deterministic `IncRef`/`DecRef` placement |
| [Exception Tables](spec--compilation--pipeline--emitter--exception_tables) | Zero-cost `ExceptionHandlerEntry` emission |
| [External Mangler](spec--compilation--pipeline--emitter--external_mangler) | `<pkg>#<sha256_16>` content-addressed symbols |
| [Static Linker](spec--compilation--pipeline--emitter--static_linker) | Standalone static dependency merging |
| [API Export](spec--compilation--pipeline--emitter--api_export) | `ExportManifest` & Section 7 AST serializer |

---

## References

### Uses / Redirects To
- [Bytecode Emitter Driver (`emitter.rs`, `pipeline.rs`)](spec--compilation--pipeline--emitter--bytecode_emitter) — Orchestrates emission of static initializers (`@init`), classes, functions, constant pools
- [Closure & Lambda Lowering (`closures.rs`)](spec--compilation--pipeline--emitter--closures) — Computes lambda free-variable captures, emits stateless `FnPtr` references for empty captu
- [Control Flow & Loop Lowering (`control_flow.rs`)](spec--compilation--pipeline--emitter--control_flow) — Lowers `if`/`else`, `switch`, `for`, `while`, `do..while`, `break`, and `continue` with ba
- [Object Allocation, Fields & Dispatch Emission (`object_model.rs`)](spec--compilation--pipeline--emitter--object_model) — Emits `AllocObject`, constructor chaining (`: super`), `GetField`/`SetField` (including `F
- [Static Partition & `@init` Layout (`static_layout.rs`)](spec--compilation--pipeline--emitter--static_layout) — Assigns deterministic `VirtualHeap` static slot indices and synthesizes topological depend
- [Sliding Register Allocator (`register_allocator.rs`)](spec--compilation--pipeline--emitter--register_allocator) — Allocates local variables and expression temporaries within 16-bit per-frame registers whi
- [Constant Pool Builder (`constant_pool.rs`)](spec--compilation--pipeline--emitter--constant_pool) — Deduplicates `i64`, `f64`, and UTF-8 `String` literals into immutable `ConstantPool` indic
- [Deterministic ARC `IncRef`/`DecRef` Insertion](spec--compilation--pipeline--emitter--arc_insertion) — Inserts deterministic retain/release instructions at copies, overwrites, block exits, `ret
- [Zero-Cost Exception Handler Tables (`exceptions.rs`)](spec--compilation--pipeline--emitter--exception_tables) — Builds `[try_start, try_end) -> handler_pc` sorted `ExceptionHandlerEntry` records pairing
- [Content-Addressed External Mangling (`external_mangler.rs`)](spec--compilation--pipeline--emitter--external_mangler) — Generates `<pkg>#<sha256_16>::<Symbol>(<params>)` external link operands and `@`-prefixed 
- [Static Dependency Bundling (`reachability.rs`)](spec--compilation--pipeline--emitter--static_linker) — Merges statically linked library bytecode containers directly into unified standalone `.sl
- [Library API Metadata Serializer (`export_api.rs`)](spec--compilation--pipeline--emitter--api_export) — Populates Section 6 `ExportManifest` and Section 7 compressed `ProgramAst` (`SLXAST01`) wh
- [SLXB Format](spec--compilation--outputs--slxb_format) — Target container binary format.
- [Runtime VM ISA](spec--runtime--execution--isa) — 8-byte opcode encoding.
- [Emission Errors](spec--compilation--diagnostics--emission_errors) — `E0301`–`E0314` diagnostics.

### Used By / Referenced From
- [Pipeline Index](spec--compilation--pipeline--README) — Final code generation stage.
- [Runtime Loader](spec--runtime--loader--binary_loader) — Loads emitted `.slxb` artifacts.
