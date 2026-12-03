> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/architecture/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Domain Architectures

| Field | Value |
| :--- | :--- |
| **Tier** | Architecture Index |
| **Architecture** | All (`language`, `compilation`, `runtime`, `toolchain`, `solixlib`, `cicd`) |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates), [`ffi/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/ffi), [`libraries/solixlib/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/libraries/solixlib), [`.github/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/.github) |
| **Last Verified** | `2026-12-03` |

## Summary
Master index of Solix's six top-level domain architectures. Each architecture document explains what its subsystem does, why it exists, how components interact, and routes readers directly to single-subject specifications under [`docs/spec/`](spec--README).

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

---

## Architecture Catalog

| Architecture | Scope & Ownership | Architecture Doc | Specifications Tree |
| :--- | :--- | :--- | :--- |
| **Language** | Lexical rules, type system, primitives, modifiers, statements & expressions | [language.md](architecture--language) | [spec/language/](spec--language--README) |
| **Compilation** | Project config (`manifest.yaml`), dependency solver, 7-phase compiler, `.slxb`/`.slxp` bundling & diagnostics | [compilation.md](architecture--compilation) | [spec/compilation/](spec--compilation--README) |
| **Runtime** | Container loading/verification, 64-bit register VM, Cranelift JIT, ARC heap, FFI SDKs, embedding & runtime traps | [runtime.md](architecture--runtime) | [spec/runtime/](spec--runtime--README) |
| **Toolchain** | Unified `solix` CLI driver, package store/caches, 19 subcommands, formatter/doc/wiki tools, LSP, DAP & VS Code | [toolchain.md](architecture--toolchain) | [spec/toolchain/](spec--toolchain--README) |
| **Solixlib** | Standard library packages (`core`, `collections`, `io`, `json`, `compress`, `crypto`, `math`, `net`, `system`, `time`) & native companion | [solixlib.md](architecture--solixlib) | [spec/solixlib/](spec--solixlib--README) |
| **CICD** | GitHub Actions workflows, security/doc verification gates, cross-language benchmarks & release automation | [cicd.md](architecture--cicd) | [spec/cicd/](spec--cicd--README) |

---

## References

### Uses / Redirects To
- [Language Architecture](architecture--language) — Core Solix syntax, types, and semantic model.
- [Compilation Architecture](architecture--compilation) — `manifest.yaml`, solver, compiler phases, bundling & binary formats.
- [Runtime VM Architecture](architecture--runtime) — Bytecode verification, VM dispatch, Cranelift JIT, ARC memory & FFI.
- [Toolchain Architecture](architecture--toolchain) — CLI dispatcher, store, commands, formatter, doc/wiki tools & IDE services.
- [Solixlib Architecture](architecture--solixlib) — Standard library classes and runtime native bindings.
- [CICD Architecture](architecture--cicd) — Continuous integration, security scanning, benchmarks & release pipelines.

### Used By / Referenced From
- [Master Documentation Hub](Home) — Top-level documentation directory hub.
- [Repository Root README](https://github.com/Jehudme/solix-language/blob/v3.4.0/README.md) — Project overview entry link.
