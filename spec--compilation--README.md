> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/compilation/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compilation Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation), [`crates/solix-common/`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common) |
| **Last Verified** | `2026-12-03` |

## Summary

The Compilation Specifications Index organizes the normative contracts governing how Solix transforms project manifests, dependency graphs, and `.slx` source files into deterministic `.slxb` bytecode binaries and `.slxp` distribution packages. Everything from initial `manifest.yaml` parsing in `solix-common` through the multi-phase compiler pipeline in `solix-compilation` is partitioned into seven focused specification domains so each stage's data structures, invariants, and failure modes remain isolated and verifiable against the Rust implementation.

Compilation begins with [Project Configuration](spec--compilation--project_config--README), where `ProjectManifest` validates project metadata, self-contained build profiles, target kinds, optimization presets, and transitive dependency visibility. From there, [Dependency System](spec--compilation--dependency_system--README) resolves version constraints, enforces SHA-256 integrity gates, and populates the visible-package dictionary, while [Compiler Inputs](spec--compilation--inputs--README) constructs `CompilationOptions`, source maps, and phase telemetry hooks.

> [!NOTE]
> For an end-to-end architectural narrative explaining how these seven subsystems interlock across crate boundaries, see the [Compilation Architecture](architecture--compilation) monograph.

Once inputs and dependencies are mounted, the [Compiler Pipeline](spec--compilation--pipeline--README) executes lexing, resilient parsing, six-pass semantic binding, bytecode optimization, and emission. The resulting artifacts are governed by [Binary Outputs](spec--compilation--outputs--README) for `.slxb`, `.slxasm`, and `.slxast` layouts, [Project Bundling](spec--compilation--bundling--README) for `solix build` orchestration and `.slxp` packaging, and [Diagnostics](spec--compilation--diagnostics--README) for structured `miette` error reporting across `E0000`–`E0405` and `E9001`.

## Compilation Domains

| Group | Scope | Entrypoint |
| :--- | :--- | :--- |
| **Project Configuration** | `manifest.yaml` schema, self-contained profiles, `TargetKind`, `optimization_level` presets, dependency visibility, and `E0401`–`E0405` | [project_config/README.md](spec--compilation--project_config--README) |
| **Dependency System** | Version requirement parsing, `ModuleSolver`, SHA-256 verification, and `--no-verify` policy | [dependency_system/README.md](spec--compilation--dependency_system--README) |
| **Compiler Inputs** | `CompilationOptions`, source maps, spans/tokens, custom phases, and phase telemetry | [inputs/README.md](spec--compilation--inputs--README) |
| **Compiler Pipeline** | Dependency import, lexer, parser, AST visitor, binder, optimizers, and bytecode emitter | [pipeline/README.md](spec--compilation--pipeline--README) |
| **Project Bundling** | `solix build` orchestrator, `.slxp` containers, `res://` staging, native bridges, and cross-compilation | [bundling/README.md](spec--compilation--bundling--README) |
| **Binary Outputs** | `.slxb` containers, content-addressed symbols, `.slxasm` disassembly, and `.slxast` metadata | [outputs/README.md](spec--compilation--outputs--README) |
| **Diagnostics** | Unified `miette` rendering and `E0000`–`E0405` / `E9001` error catalogs | [diagnostics/README.md](spec--compilation--diagnostics--README) |

---

## References

### Uses / Redirects To
- [Project Config Index](spec--compilation--project_config--README) — Specifies `manifest.yaml` parsing, self-contained profiles, target kinds, optimization presets, visibility boundaries, and `E0401`–`E0405` diagnostics.
- [Dependency System Index](spec--compilation--dependency_system--README) — Specifies semantic version constraint resolution, `ModuleSolver`, and cryptographic SHA-256 dependency verification.
- [Compiler Inputs Index](spec--compilation--inputs--README) — Specifies `CompilationOptions`, source file management, span/token tracking, and pipeline telemetry contracts.
- [Pipeline Index](spec--compilation--pipeline--README) — Specifies the sequential compiler phases from dependency ingestion through lexing, parsing, binding, optimization, and emission.
- [Bundling Index](spec--compilation--bundling--README) — Specifies `ProjectBuilder`, `.slxp` ZIP container assembly, resource staging, and native cross-compilation bridges.
- [Outputs Index](spec--compilation--outputs--README) — Specifies `.slxb` binary sections, content-addressed symbol mangling, `.slxasm` disassembly, and `SLXAST01` export metadata.
- [Diagnostics Index](spec--compilation--diagnostics--README) — Specifies `miette`-backed diagnostic rendering and the complete `E0000`–`E0405` and `E9001` error catalogs.

### Used By / Referenced From
- [Compilation Architecture](architecture--compilation) — Parent domain monograph that delegates formal subsystem contracts to these seven specification directories.
- [Specifications Hub](spec--README) — Top-level specification portal indexing `compilation` alongside the other five Solix architectures.
- [Project Config Index](spec--compilation--project_config--README) — Direct child category covering project configuration and manifest validation.
- [Dependency System Index](spec--compilation--dependency_system--README) — Direct child category covering dependency resolution and verification.
- [Compiler Inputs Index](spec--compilation--inputs--README) — Direct child category covering compiler configuration inputs and source tracking.
- [Pipeline Index](spec--compilation--pipeline--README) — Direct child category covering the core compilation phases.
- [Bundling Index](spec--compilation--bundling--README) — Direct child category covering packaging and native build orchestration.
- [Outputs Index](spec--compilation--outputs--README) — Direct child category covering emitted binary and metadata formats.
- [Diagnostics Index](spec--compilation--diagnostics--README) — Direct child category covering compiler and manifest error catalogs.
