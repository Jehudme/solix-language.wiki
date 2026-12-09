> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/toolchain/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Toolchain Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-toolchain), [`crates/solix-lsp/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-lsp), [`crates/solix-dap/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap), [`editors/vscode/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/editors/vscode) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix Toolchain layer provides the user-facing command-line driver, package distribution infrastructure, developer productivity tools, and editor protocol services that orchestrate compilation and execution without embedding compiler or virtual machine internals directly in CLI glue. Rather than exposing raw compiler phases or VM invocation flags as separate binaries, the `solix` executable unifies project scaffolding, dependency resolution, native cross-compilation, bytecode execution, formatting, documentation generation, and IDE integration behind a single `#![forbid(unsafe_code)]` Rust workspace.

Structurally, the toolchain specifications are partitioned into five cohesive subsystems so each operational concern remains isolated and independently verifiable. At the front door, the [CLI Core](spec--toolchain--cli--README) subsystem governs `clap` argument parsing, the zero-overhead `solix run` fast path, compile-time embedded asset materialization, cross-platform subprocess spawning, and process telemetry. Beneath it, the [Package Store](spec--toolchain--store--README) subsystem manages the `~/.solix/` on-disk layout, `registry.json` metadata, cryptographic SHA-256 verification, and first-run standard library bootstrapping.

> [!NOTE]
> For the end-to-end architectural monograph describing how these five subsystems interact across build, run, and IDE workflows, consult the [Toolchain Architecture](architecture--toolchain). When a command delegates into semantic analysis, bytecode emission, or VM execution, its specification links directly into the [Compilation Specifications](spec--compilation--README) and [Runtime Specifications](spec--runtime--README).

Day-to-day developer workflows are specified across the remaining three groups: the [CLI Commands](spec--toolchain--commands--README) index documents all 19 `solix` subcommands and their flags, the [Developer Tools](spec--toolchain--tools--README) group covers code formatting (`fmt`), API documentation (`doc`), and the offline HTML portal (`wiki`), and the [Editor Services](spec--toolchain--services--README) group specifies the Language Server (`lsp`), Debug Adapter (`dap`), and Visual Studio Code extension.

## Toolchain Subsystems

| Group | Scope | Link |
| :--- | :--- | :--- |
| **CLI Core** | `clap` entrypoint, fast-path `run` parser, subprocess runner, telemetry, and embedded assets | [cli/README.md](spec--toolchain--cli--README) |
| **Package Store** | `~/.solix/` store layout, caches, SHA-256 helpers, `registry.json`, and bundled bootstrap | [store/README.md](spec--toolchain--store--README) |
| **CLI Commands** | Individual specifications for all 19 `solix` subcommands, arguments, and flags | [commands/README.md](spec--toolchain--commands--README) |
| **Developer Tools** | Formatter (`fmt`), API doc generator (`doc`), and offline HTML portal (`wiki`) | [tools/README.md](spec--toolchain--tools--README) |
| **Editor Services** | Language Server (`lsp`), Debug Adapter (`dap`), and VS Code extension | [services/README.md](spec--toolchain--services--README) |

---

## References

### Uses / Redirects To
- [CLI Core Index](spec--toolchain--cli--README) — Specifies root CLI argument dispatch, subprocess resolution, telemetry reporting, and embedded asset materialization.
- [Package Store Index](spec--toolchain--store--README) — Specifies the `~/.solix/` store layout, `registry.json` index, caches, SHA-256 helpers, and bundled package bootstrap.
- [Commands Index](spec--toolchain--commands--README) — Documents all 19 `solix` subcommands, their flags, defaults, and exit behaviors.
- [Tools Index](spec--toolchain--tools--README) — Covers the source formatter, API documentation generator, and offline HTML wiki generator.
- [Services Index](spec--toolchain--services--README) — Covers the Language Server Protocol (`lsp`), Debug Adapter Protocol (`dap`), and VS Code extension.
- [Compilation Specifications](spec--compilation--README) — Defines the compiler pipeline, `.slxb` / `.slxp` container formats, and `manifest.yaml` schema invoked by build and compile commands.
- [Runtime Specifications](spec--runtime--README) — Defines the VM execution engine, ARC memory management, JIT modes, and trap semantics invoked by `solix run` and `solix test`.

### Used By / Referenced From
- [Toolchain Architecture](architecture--toolchain) — Parent domain monograph that routes implementers into each toolchain specification group.
- [Specifications Hub](spec--README) — Top-level specifications index linking all six Solix architecture domains.
- [CLI Core Index](spec--toolchain--cli--README) — Child subsystem specification group for CLI infrastructure.
- [Package Store Index](spec--toolchain--store--README) — Child subsystem specification group for local package storage and caching.
- [Commands Index](spec--toolchain--commands--README) — Child subsystem specification group for all 19 CLI subcommands.
- [Tools Index](spec--toolchain--tools--README) — Child subsystem specification group for formatting and documentation tooling.
- [Services Index](spec--toolchain--services--README) — Child subsystem specification group for IDE and debugger protocols.
