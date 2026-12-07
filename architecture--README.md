> **Documentation Snapshot:** Published for **Solix v3.5.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.5.0/docs/architecture/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Domain Architectures

| Field | Value |
| :--- | :--- |
| **Tier** | Architecture Index |
| **Architecture** | All (`language`, `compilation`, `runtime`, `toolchain`, `solixlib`, `cicd`) |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates), [`ffi/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/ffi), [`libraries/solixlib/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib), [`.github/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/.github) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix platform separates cleanly into six orthogonal domain architectures so language design, deterministic compilation, safe runtime execution, developer ergonomics, standard library evolution, and release automation remain decoupled behind explicit contracts. Rather than concentrating syntax parsing, bytecode emission, VM scheduling, package downloads, and CLI flags inside one monolithic driver, each architectural domain owns strict Rust workspace crates, clear intermediate representations, and hard safety boundaries verified continuously in CI.

At the foundation, the [Language Architecture](architecture--language) defines the statically typed, class-oriented surface syntax and deterministic RAII ownership semantics consumed by frontend analyzers. Those rules flow into the `#![forbid(unsafe_code)]` kernel of the [Compilation Architecture](architecture--compilation), which translates declarative `manifest.yaml` configurations and `.slx` translation units into content-addressed `.slxb` register bytecode containers and cross-platform `.slxp` distribution archives. Once packaged or invoked directly, the [Runtime VM Architecture](architecture--runtime) executes those containers inside a verified 64-bit register virtual machine equipped with tiered or eager Cranelift `0.138` JIT compilation, immediate deterministic ARC reclamation (`~ClassName()`), bounded cycle collection, and C/Rust FFI bridges.

Developer tooling, standard libraries, and automated release engineering wrap those three execution layers without diluting core crate boundaries. The [Toolchain Architecture](architecture--toolchain) exposes the unified `solix` CLI binary, local content-addressed package store, embedded offline HTML portal (`solix wiki`), LSP 3.17 language server, DAP debugger, and VS Code extension; the [Solixlib Architecture](architecture--solixlib) supplies bundled standard library namespaces backed selectively by the `solixlib_native` Rust FFI companion crate; and the [CICD Architecture](architecture--cicd) automates cross-OS test matrices, supply-chain security audits, documentation parity verification, benchmark comparisons, Dependabot automation, and the `dev -> master` release train. Every architecture monograph explains its full end-to-end mechanics in depth and redirects gradually into the formal contracts organized under [`docs/spec/`](spec--README).

```mermaid
flowchart LR
    Toolchain["Toolchain Architecture"] --> Compilation["Compilation Architecture"]
    Toolchain --> Runtime["Runtime VM Architecture"]
    Toolchain --> Solixlib["Solixlib Architecture"]
    Language["Language Architecture"] --> Compilation
    Language --> Runtime
    Compilation --> Runtime
    Solixlib --> Compilation
    Solixlib --> Runtime
    CICD["CICD Architecture"] --> Toolchain
    CICD --> Solixlib
```

> [!TIP]
> Start with the domain monograph matching your subsystem below. Each monograph explains how that entire pillar works from first principles and links gradually to exact single-subject specifications whenever you need grammar productions, binary byte offsets, CLI flags, or error catalogs.

---

## Architecture Catalog

| Architecture | Scope & Ownership | Architecture Monograph | Specifications Tree |
| :--- | :--- | :--- | :--- |
| **Language** | Lexical rules, static type system, primitives, modifiers, declarations, control flow & expressions | [language.md](architecture--language) | [spec/language/](spec--language--README) |
| **Compilation** | Project config (`manifest.yaml`), dependency solver, 7-phase compiler, `.slxb`/`.slxp` bundling & diagnostics | [compilation.md](architecture--compilation) | [spec/compilation/](spec--compilation--README) |
| **Runtime** | Container loading/verification, 64-bit register VM, Cranelift JIT, ARC heap, FFI SDKs, embedding & runtime traps | [runtime.md](architecture--runtime) | [spec/runtime/](spec--runtime--README) |
| **Toolchain** | Unified `solix` CLI driver, package store/caches, 19 subcommands, formatter/doc/wiki tools, LSP, DAP & VS Code | [toolchain.md](architecture--toolchain) | [spec/toolchain/](spec--toolchain--README) |
| **Solixlib** | Standard library packages (`core`, `collections`, `io`, `json`, `compress`, `crypto`, `math`, `net`, `system`, `time`) & native companion | [solixlib.md](architecture--solixlib) | [spec/solixlib/](spec--solixlib--README) |
| **CICD** | GitHub Actions workflows, security/doc verification gates, cross-language benchmarks & release pipelines | [cicd.md](architecture--cicd) | [spec/cicd/](spec--cicd--README) |

---

## References

### Uses / Redirects To
- [Language Architecture](architecture--language) — Explains Solix lexical structure, static nominal/structural types, modifiers, statements, expressions, and ownership semantics end-to-end.
- [Compilation Architecture](architecture--compilation) — Explains `manifest.yaml` resolution, dependency graphs, `#![forbid(unsafe_code)]` compiler passes, native bridges, and binary packaging.
- [Runtime VM Architecture](architecture--runtime) — Explains bytecode verification, relocation, register ISA dispatch, Cranelift JIT compilation, deterministic ARC memory, and C/Rust FFI bridges.
- [Toolchain Architecture](architecture--toolchain) — Explains the CLI driver, local package store, 19 user subcommands, embedded portal builder, LSP 3.17, DAP, and VS Code integration.
- [Solixlib Architecture](architecture--solixlib) — Explains bundled standard library namespaces, `solixlib_native` FFI boundaries, ARC collections semantics, and `E0330`–`E0334` diagnostics.
- [CICD Architecture](architecture--cicd) — Explains workflow orchestration, security and documentation parity gates, performance benchmarks, Dependabot automation, and production releases.

### Used By / Referenced From
- [Master Documentation Hub](Home) — Routes contributors and readers from the documentation entry portal into all six domain architectures.
- [Repository Root README](https://github.com/Jehudme/solix-language/blob/v3.5.0/README.md) — Links repository visitors directly to the core architectural pillars.
