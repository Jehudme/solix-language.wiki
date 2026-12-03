> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/loader/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Runtime Loader Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/context.rs`](../../../../../crates/solix-runtime/src/context.rs), [`crates/solix-runtime/src/verifier.rs`](../../../../../crates/solix-runtime/src/verifier.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies container deserialization, dependency integrity checks, bytecode verification, static initialization ordering, and entrypoint resolution.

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
- [Binary Container Loader](spec--runtime--loader--binary_loader) — Deserializes `.slxb` and extracted `.slxp` payloads via checked `BinaryProgram::from_bytes
- [Load-Time Dependency & Native Verification](spec--runtime--loader--dependency_verification) — Validates external `<pkg>#<sha256_16>` binary hashes and host native library SHA-256 diges
- [Pre-Execution Bytecode Verifier](spec--runtime--loader--bytecode_verifier) — Audits every `CompiledFunction` prior to execution: valid opcode bytes, register indices `
- [Topological `@init` Static Initialization](spec--runtime--loader--static_initialization) — Executes `@init` static field initializers strictly post-order (dependencies before caller
- [Entrypoint Discovery & Signature Validation](spec--runtime--loader--entry_resolution) — Locates `public static` `Main::main` (or explicit `--entry` symbol), rejecting missing ent
- [Execution ISA](spec--runtime--execution--isa) — Verified opcode specifications.
- [Runtime Errors](spec--runtime--errors--runtime_traps) — Loader trap codes.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime tree.
- [Runtime Context](spec--runtime--embedding--runtime_context) — Drives container loading.
- [Toolchain Run Command](spec--toolchain--commands--run) — Loads target binaries/packages.
- [Toolchain Test Command](spec--toolchain--commands--test) — Resolves `TestRunner::test` entry.
- [DAP Launch](spec--toolchain--services--dap--launch) — Attaches verifier & entry debuggee.
