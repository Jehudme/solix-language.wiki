> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/spec/runtime/loader/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Runtime Loader Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/context.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-runtime/src/context.rs), [`crates/solix-runtime/src/verifier.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.1/crates/solix-runtime/src/verifier.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The Runtime Loader pipeline transforms one or more `.slxb` compiled binaries or extracted `.slxp` package payloads into a verified, relocated `RuntimeContext` ready for VM execution. Because Solix supports multi-module dynamic linking, content-addressed external packages, and native C-ABI shared libraries, the loader must establish memory-safety, cryptographic-integrity, and symbol-uniqueness guarantees before any guest instruction is dispatched.

The pipeline proceeds through five sequential stages. First, the [Binary Container Loader](spec--runtime--loader--binary_loader) deserializes raw `.slxb` byte streams with strict bounds checking, detects duplicate global definitions, and relocates static slots, function tables, and class vtables into a unified address space. In parallel with multi-binary ingestion, [Load-Time Dependency & Native Verification](spec--runtime--loader--dependency_verification) performs a breadth-first traversal of declared package dependencies and validates both bytecode SHA-256 digests and host shared-library checksums. Once all units and native libraries are assembled, the [Pre-Execution Bytecode Verifier](spec--runtime--loader--bytecode_verifier) proves register-window, branch-target, pool, static-slot, and object-field bounds across every function before sentinel `Return` instructions are appended.

> [!IMPORTANT]
> Every parsing, relocation, dependency-checking, and verification module in `solix-common` and `solix-runtime` (`binary.rs`, `project.rs`, `context.rs`, and `verifier.rs`) is compiled with `#![forbid(unsafe_code)]`. Only after those pure-Rust proofs succeed does `VirtualMachine` transition into `#![deny(unsafe_op_in_unsafe_fn)]` execution paths.

After `RuntimeContext` construction completes, [Topological `@init` Static Initialization](spec--runtime--loader--static_initialization) orders module static initializers post-order across dependency edges so every dependency's static fields are populated before dependent modules observe them. Finally, [Entrypoint Discovery & Signature Validation](spec--runtime--loader--entry_resolution) resolves the target `Main::main` or `--entry` symbol, validates its visibility and signature, packs CLI arguments if requested, and hands control to the execution engine.

## Loader Pipeline

| Stage | Purpose |
| :--- | :--- |
| [Binary Loader](spec--runtime--loader--binary_loader) | Parses `.slxb`/`.slxp`, interns constants & relocates modules |
| [Dependency Verification](spec--runtime--loader--dependency_verification) | SHA-256 package & native library validation |
| [Bytecode Verifier](spec--runtime--loader--bytecode_verifier) | Bounds-checks opcodes, registers, jumps & pools |
| [Static Initialization](spec--runtime--loader--static_initialization) | Topological post-order `@init` evaluation |
| [Entry Resolution](spec--runtime--loader--entry_resolution) | Resolves `Main::main` / `--entry` (`R0008`, `R0020`) |

---

## References

### Uses / Redirects To
- [Binary Container Loader](spec--runtime--loader--binary_loader) — Deserializes `.slxb` payloads via checked `BinaryProgram::from_bytes`, computes single-pass `content_sha256`, interns strings, and relocates multi-binary tables (`R0013`, `R0024`).
- [Load-Time Dependency & Native Verification](spec--runtime--loader--dependency_verification) — Runs BFS dependency resolution, validates `<pkg>#<sha256_16>` hashes and native library SHA-256 digests, and documents `--no-verify` (`R0023`, `R0025`).
- [Pre-Execution Bytecode Verifier](spec--runtime--loader--bytecode_verifier) — Audits every `CompiledFunction` via `verify_program_with_classes` for opcode, register, jump, pool, static, and field-offset invariants prior to sentinel `Return` insertion (`R0010`, `R0012`, `R0013`).
- [Topological `@init` Static Initialization](spec--runtime--loader--static_initialization) — Orders and executes `@init` static initializers post-order across dependencies during `VirtualMachine::new_initialized`.
- [Entrypoint Discovery & Signature Validation](spec--runtime--loader--entry_resolution) — Resolves `Main::main` or `--entry`, enforces `public` visibility and CLI parameter/return contracts, and injects `string[] args` (`R0008`, `R0020`).
- [Execution ISA](spec--runtime--execution--isa) — Defines the 64-bit instruction encodings and opcode semantics audited by the bytecode verifier.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Documents all loader and execution trap codes including `R0008`, `R0013`, `R0020`, and `R0023`–`R0025`.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — References this loader index as the first stage of the runtime specification hierarchy.
- [Runtime Context](spec--runtime--embedding--runtime_context) — Describes the host-facing `RuntimeContext` struct whose `new` constructor orchestrates the loader pipeline.
- [Toolchain Run Command](spec--toolchain--commands--run) — Invokes the loader pipeline when executing compiled `.slxb` or `.slxp` artifacts from the CLI.
- [Toolchain Test Command](spec--toolchain--commands--test) — Invokes the loader pipeline with `TestRunner::test` entrypoint resolution.
- [DAP Launch](spec--toolchain--services--dap--launch) — Configures debugged target loading, verification, and entrypoint attachment through the loader pipeline.
