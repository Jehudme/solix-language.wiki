> **Documentation Snapshot:** Published for **Solix v3.10.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.0/docs/spec/runtime/embedding/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Host VM Embedding Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/options.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-runtime/src/options.rs), [`crates/solix-runtime/src/context.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-runtime/src/context.rs), [`crates/solix-runtime/src/vm/engine.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-runtime/src/vm/engine.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The Host VM Embedding subsystem defines the public Rust API surface through which host applications—such as the `solix` CLI runner, the `solix test` harness, the Debug Adapter Protocol (DAP) server, and custom Rust embedders—configure, load, execute, and tear down Solix bytecode programs. Rather than exposing raw interpreter internals or unvalidated memory pointers, the embedding layer enforces a strict three-stage lifecycle: declarative configuration via [`RuntimeOptions`](spec--runtime--embedding--runtime_options), AOT-verified multi-binary linking via [`RuntimeContext`](spec--runtime--embedding--runtime_context), and stateful execution via [`VirtualMachine`](spec--runtime--embedding--virtual_machine).

This separation isolates untrusted or untuned configuration inputs from execution hot loops. Both `options.rs` and `context.rs` compile under `#![forbid(unsafe_code)]`, guaranteeing that binary deserialization, dependency SemVer resolution, SHA-256 verification, symbol deduplication, and Tier 1 bytecode verification cannot introduce memory corruption. Only once a `RuntimeContext` has been constructed and verified does `VirtualMachine` allocate the [`VirtualHeap`](spec--runtime--memory--virtual_heap), intern constant-pool strings, and enter `#![deny(unsafe_op_in_unsafe_fn)]` dispatch code.

> [!NOTE]
> Embedders that expose C-ABI native functions or load dynamic shared libraries (`.so`, `.dll`, `.dylib`) configure those bindings through `RuntimeOptions` and `RuntimeContext`, while the actual C-ABI callback signatures and `SolixVmContext` jump-table layout are governed by the [FFI Subsystem](spec--runtime--ffi--README).

## Embedding Lifecycle & Entrypoints

A host application begins by building a `RuntimeOptions` struct specifying heap capacity, call stack limits, JIT overrides, cycle-collector parameters, sandboxing policy, and input `.slxb` binaries or file paths. Passing that configuration into `RuntimeContext::new` resolves transitive package dependencies, relocates static variable slots and function/vtable indices across all loaded units, attaches native libraries, and executes the [Bytecode Verifier](spec--runtime--loader--bytecode_verifier). Finally, the host instantiates `VirtualMachine::new_initialized` (or `VirtualMachine::try_new` followed by `initialize_statics`) to execute standalone `execute()` runs or reusable multi-entrypoint `invoke_entry()` calls before deterministic RAII cleanup via `shutdown()`, `verify_clean_memory()`, and `Drop` (see the [End-to-End Rust Embedding Example](spec--runtime--embedding--virtual_machine#end-to-end-rust-embedding-example)).

| Type | Responsibility | Source Module |
| :--- | :--- | :--- |
| [`RuntimeOptions`](spec--runtime--embedding--runtime_options) | Heap, stack, JIT, cycle collector, sandbox, checksum & `OutputSink` configuration | [`crates/solix-runtime/src/options.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-runtime/src/options.rs) |
| [`RuntimeContext`](spec--runtime--embedding--runtime_context) | Multi-binary loading, SHA-256 validation, relocation, symbol tables & AOT verification | [`crates/solix-runtime/src/context.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-runtime/src/context.rs) |
| [`VirtualMachine`](spec--runtime--embedding--virtual_machine) | `@init`, `execute`, `invoke_entry`, ARC release, `VmTelemetry` & `shutdown` | [`crates/solix-runtime/src/vm/engine.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-runtime/src/vm/engine.rs) |

---

## References

### Uses / Redirects To
- [Runtime Configuration (`RuntimeOptions`)](spec--runtime--embedding--runtime_options) — Specifies the `#![forbid(unsafe_code)]` builder API, default resource limits, JIT override policy, cycle-collector thresholds, and stdout/stderr `OutputSink` interception.
- [Coordinated Binary Context (`RuntimeContext`)](spec--runtime--embedding--runtime_context) — Specifies multi-binary loading, SemVer/SHA-256 dependency resolution, symbol deduplication (`R0024`), instruction relocation, and Tier 1 verification.
- [Virtual Machine Lifecycle (`VirtualMachine`)](spec--runtime--embedding--virtual_machine) — Specifies VM construction, `@init` static initialization, `execute()` and `invoke_entry()` dispatch, `VmTelemetry`, and RAII `shutdown()`.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime architecture index linking embedding, loader, execution, memory, FFI, and error specifications.
- [Toolchain Run Command](spec--toolchain--commands--run) — Documents how `solix run` translates CLI flags into `RuntimeOptions` and drives `VirtualMachine::execute()`.
- [DAP Launch](spec--toolchain--services--dap--launch) — Documents how the debug adapter attaches `VmDebugHook` and `OutputSink` to a `VirtualMachine` instance.
