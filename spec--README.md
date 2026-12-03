> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Specification Hub |
| **Architecture** | All (`language`, `compilation`, `runtime`, `toolchain`, `solixlib`, `cicd`) |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates), [`ffi/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/ffi), [`libraries/solixlib/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/libraries/solixlib), [`scripts/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/scripts) |
| **Last Verified** | `2026-12-03` |

## Summary
Master specification directory uniting Solix's formal contracts and component reference pages under six domain subdirectories matching the six [Domain Architectures](architecture--README).

> [!NOTE]
> Every file under `docs/spec/` covers one single subject, follows the standard metadata header and callout schema ([GL-0010](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/authoring-docs.md)), satisfies its Architecture-Specific Ruleset ([GL-0005](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/authoring-specs.md)), and maintains bidirectional `Uses` / `Used By` links.

---

## Specification Domains

| Specification Tree | Governing Architecture | Focus |
| :--- | :--- | :--- |
| [spec/language/](spec--language--README) | [Language Architecture](architecture--language) | Lexical rules, type system, 16 primitives, 13 modifiers, statements & expressions |
| [spec/compilation/](spec--compilation--README) | [Compilation Architecture](architecture--compilation) | `manifest.yaml`, dependency solver, compiler inputs, 7 pipeline phases, bundling, outputs & diagnostics |
| [spec/runtime/](spec--runtime--README) | [Runtime VM Architecture](architecture--runtime) | Loader/verifier, bytecode ISA, JIT, ARC heap & cycle collection, FFI SDKs, embedding & traps |
| [spec/toolchain/](spec--toolchain--README) | [Toolchain Architecture](architecture--toolchain) | CLI dispatcher, package store/caches, 19 subcommands, dev tools & LSP/DAP/VS Code services |
| [spec/solixlib/](spec--solixlib--README) | [Solixlib Architecture](architecture--solixlib) | Standard library packaging, core, collections, I/O, JSON, compression, crypto, math, net, system, time & errors |
| [spec/cicd/](spec--cicd--README) | [CICD Architecture](architecture--cicd) | GitHub workflows, verification scripts, benchmark harness & release automation |

---

## References

### Uses / Redirects To
- [Language Specifications](spec--language--README) — Surface grammar, types, primitives, modifiers, statements & expressions.
- [Compilation Specifications](spec--compilation--README) — Config, solver, inputs, pipeline, bundling, binary formats & compiler diagnostics.
- [Runtime Specifications](spec--runtime--README) — Loader, VM ISA/JIT, memory, FFI, embedding & runtime traps.
- [Toolchain Specifications](spec--toolchain--README) — CLI core, store, commands, tools & editor protocol services.
- [Solixlib Specifications](spec--solixlib--README) — Standard library classes, interfaces, native companions & stdlib errors.
- [CICD Specifications](spec--cicd--README) — Automation workflows, verification gates, benchmarks & release pipelines.

### Used By / Referenced From
- [Master Documentation Hub](Home) — Top-level documentation directory hub.
- [Architectures Index](architecture--README) — Domain architecture index.
