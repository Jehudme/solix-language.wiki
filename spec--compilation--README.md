> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compilation Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/`](../../../../crates/solix-compilation/), [`crates/solix-common/`](../../../../crates/solix-common/) |
| **Last Verified** | `2026-12-03` |

## Summary
Organizes all normative specifications for project configuration (`manifest.yaml`), dependency solving, compiler inputs, the 7-phase compilation pipeline, project bundling, binary outputs, and diagnostics.

## Compilation Domains

| Group | Scope | Entrypoint |
| :--- | :--- | :--- |
| **Project Configuration** | `manifest.yaml`, self-contained profiles, `target_kind`, `optimization_level`, dependency visibility & `E0401`–`E0405` | [project_config/README.md](spec--compilation--project_config--README) |
| **Dependency System** | Version requirement strings, `ModuleSolver`, SHA-256 verification & `--no-verify` | [dependency_system/README.md](spec--compilation--dependency_system--README) |
| **Compiler Inputs** | `CompilationOptions`, source maps, spans/tokens, custom phases & phase telemetry | [inputs/README.md](spec--compilation--inputs--README) |
| **Compiler Pipeline** | Dependency import, lexer, parser, AST visitor, binder, optimizers & bytecode emitter | [pipeline/README.md](spec--compilation--pipeline--README) |
| **Project Bundling** | `solix build` orchestrator, `.slxp` containers, `res://` staging, native bridges & cross-compilation | [bundling/README.md](spec--compilation--bundling--README) |
| **Binary Outputs** | `.slxb` containers, content-addressed symbols, `.slxasm` disassembly & `.slxast` metadata | [outputs/README.md](spec--compilation--outputs--README) |
| **Diagnostics** | Unified `miette` rendering and `E0000`–`E0405` / `E9001` error catalogs | [diagnostics/README.md](spec--compilation--diagnostics--README) |

---

## References

### Uses / Redirects To
- [Project Config Index](spec--compilation--project_config--README) — Manifest schema, profiles & visibility.
- [Dependency System Index](spec--compilation--dependency_system--README) — Solver & integrity verification.
- [Compiler Inputs Index](spec--compilation--inputs--README) — Options, spans & telemetry.
- [Pipeline Index](spec--compilation--pipeline--README) — Compilation phases from imports to emitter.
- [Bundling Index](spec--compilation--bundling--README) — Package builder & `.slxp` packaging.
- [Outputs Index](spec--compilation--outputs--README) — Emitted `.slxb`, `.slxasm`, `.slxast` contracts.
- [Diagnostics Index](spec--compilation--diagnostics--README) — Lexing, parsing, binding & emission errors.

### Used By / Referenced From
- [Compilation Architecture](architecture--compilation) — Parent domain architecture.
- [Specifications Hub](spec--README) — Top-level specifications portal.
- [Project Config](spec--compilation--project_config--README) — Direct child domain.
- [Dependency System](spec--compilation--dependency_system--README) — Direct child domain.
- [Compiler Inputs](spec--compilation--inputs--README) — Direct child domain.
- [Pipeline](spec--compilation--pipeline--README) — Direct child domain.
- [Bundling](spec--compilation--bundling--README) — Direct child domain.
- [Outputs](spec--compilation--outputs--README) — Direct child domain.
- [Diagnostics](spec--compilation--diagnostics--README) — Direct child domain.
