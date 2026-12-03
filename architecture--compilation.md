> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/architecture/compilation.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compilation Architecture

| Field | Value |
| :--- | :--- |
| **Tier** | Architecture |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-compilation), [`crates/solix-common/src/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-common/src) |
| **Last Verified** | `2026-12-03` |

## Summary
The Compilation Architecture transforms Solix project manifests (`manifest.yaml`), dependency requirements, and `.slx` source trees into verified, content-addressed bytecode containers (`.slxb`) and cross-platform distributable packages (`.slxp`).

> [!IMPORTANT]
> Compilation is strictly separated from CLI command dispatch: [`CompilationPipeline`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-compilation/src/pipeline.rs) operates deterministically over [`CompilationOptions`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-compilation/src/CompilationContext.rs) with `#![forbid(unsafe_code)]`, leaving process exit codes and terminal rendering to the Toolchain Architecture.

---

## End-to-End Compilation & Packaging Topology

```mermaid
flowchart LR
    Manifest["manifest.yaml & Options"] --> Deps["1. Dependency Resolution"]
    Deps --> Lex["2. Lexing"]
    Lex --> Parse["3. Parsing & AST"]
    Parse --> Bind["4. Multi-Pass Binder"]
    Bind --> Opt["5. AST / Bytecode Optimizers"]
    Opt --> Emit["6. Register Bytecode Emitter"]
    Emit --> Slxb[".slxb Container"]
    Slxb --> Bundle["Project Builder & Native Bridges"]
    Bundle --> Slxp[".slxp Package Archive"]
```

* **Project Config & Dependencies:** `manifest.yaml` schema, self-contained profiles (`release`/`debug`/`test`/custom), target kinds (`executable` vs `library`), transitive `private`/`public` dependency visibility, version solver, and SHA-256 package verification.
* **Core Compiler Pipeline:** Pluggable `CompilationPhase` sequence covering dependency symbol import, resilient lexing/parsing, AST visitor traversal, 6-stage semantic binder + generic call normalization, AST/bytecode optimization & escape analysis, and 64-bit register bytecode emission with content-addressed extern mangling (`<pkg>#<sha256_16>`).
* **Bundling, Outputs & Diagnostics:** Project building with hooks and Cargo/CMake native bridge detection into slim `.slxp` ZIP bundles, `.slxb` binary layout, `.slxasm` disassembly, `.slxast` exported API metadata, and structured diagnostics (`E0000`–`E0405`, `E9001`).

---

## References

### Uses / Redirects To
- [Compilation Specifications Index](spec--compilation--README) — Entrypoint into project config, solver, inputs, phases, bundling, outputs & diagnostics.
- [Language Architecture](architecture--language) — Grammar and semantic rules enforced during lexing, parsing & binding.
- [Runtime VM Architecture](architecture--runtime) — Target bytecode ISA, ARC invariants, and exception table consumers.
- [Toolchain Architecture](architecture--toolchain) — CLI subcommands (`check`, `compile`, `build`, `add`) invoking the compiler and builder.

### Used By / Referenced From
- [Architectures Index](architecture--README) — Top-level architecture hub.
- [Compilation Specifications Index](spec--compilation--README) — Child specification tree.
- [Toolchain Architecture](architecture--toolchain) — Compiler/builder consumer.
- [Runtime VM Architecture](architecture--runtime) — Bytecode and container consumer.
- [Solixlib Architecture](architecture--solixlib) — Compiled via `manifest.yaml` library builds.
- [Benchmarks Harness Specification](spec--cicd--benchmarks--harness) — Measures compiler latency phases.
