> **Documentation Snapshot:** Published for **Solix v1.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.8.0/docs/architecture/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Compiler & Virtual Machine Architecture

This directory provides deep technical specifications and internal implementation blueprints for the Solix language compiler toolchain, modular binder passes, memory management subsystem, and register virtual machine execution engine.

---

## Architecture Documents

- [`pipeline.md`](architecture--pipeline) — The complete compilation and execution pipeline: Lexer $\to$ Parser $\to$ Binder $\to$ Optimizer $\to$ Emitter $\to$ Runtime Register VM.
- [`binder_passes.md`](architecture--binder_passes) — Detailed mechanics of semantic passes: Symbol Discovery, Hierarchy & Member Layout, Type Checking & ARC Hook Insertion, and Generic Monomorphization.
- [`memory_model.md`](architecture--memory_model) — Byte-addressed virtual heap, 8-byte `BlockHeader` packing, natural field alignment, and `BlockTag` metadata.
- [`arc_internals.md`](architecture--arc_internals) — Deterministic Automatic Reference Counting (ARC), cycle prevention via `weak` references, and segregated free-list recycling.
- [`exception_unwinding.md`](architecture--exception_unwinding) — Table-driven zero-cost exception handling, VTable catch matching, and cleanup trampolines.

---

## Architectural Principles

1. **Deterministic Lifecycle**: Solix eliminates non-deterministic tracing garbage collection pauses in favor of compile-time inserted ARC reference tracking and immediate free-list block recycling.
2. **Fixed-Width Register VM**: Bytecode instructions are uniformly encoded into 64-bit aligned words supporting sliding register windows, eliminate stack thrashing, and optimize dispatch cache locality.
3. **Memory Safety Without Unsafe Rust**: The entire compiler and runtime engine is authored under `#![forbid(unsafe_code)]`, enforcing zero undefined behavior through checked slicing and validated byte encodings.
4. **Zero-Cost Abstractions**: Exceptions incur zero CPU instruction overhead on happy paths through static PC lookup tables, while generic data structures monomorphize into specialized native layouts.
