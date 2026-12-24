> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/toolchain/commands/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CLI Subcommands Reference Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/cli.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix` command-line interface is the unified developer entrypoint for scaffolding Solix projects, managing local dependencies, type-checking source trees, compiling bytecode binaries, packaging multi-platform archives, executing programs on the virtual machine, and hosting IDE language and debug servers. Rather than splitting responsibilities across separate wrapper scripts or auxiliary binaries, all 20 subcommands are defined declaratively in `enum Commands` inside [`crates/solix-toolchain/src/cli.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-toolchain/src/cli.rs) using `clap` derive parsers and dispatched from a single Rust executable.

Every subcommand shares a consistent operational model: project-oriented commands discover `manifest.yaml` (walking upward when needed while stopping at `.git` or home directory boundaries), resolve dependencies against the local package store under `~/.solix/packages/`, and delegate heavy lifting to the `solix-compilation` and `solix-runtime` workspace crates. For details on top-level binary invocation, `--version` metadata, and argument routing, consult the [CLI Dispatcher](spec--toolchain--cli--dispatcher) specification; for how local packages and caches are laid out on disk, see the [Package Store](spec--toolchain--store--package_store) specification.

> [!NOTE]
> Subcommands that compile, check, or build Solix code delegate their semantic and codegen stages to the [Compilation Pipeline](spec--compilation--pipeline--README), while execution subcommands (`run`, `test`) instantiate the virtual machine described in the [Runtime Architecture](architecture--runtime).

## Subcommand Registry (20 Commands)

| Command | Summary |
| :--- | :--- |
| [`solix new`](spec--toolchain--commands--new) | Scaffolds new declarative Solix packages and dual-mode Rust, C, or C++ native subprojects. |
| [`solix init`](spec--toolchain--commands--init) | Initializes a `manifest.yaml` inside an existing directory without overwriting existing sources. |
| [`solix add`](spec--toolchain--commands--add) | Resolves a package requirement in the local store and registers its `DependencySpec` in `manifest.yaml`. |
| [`solix update`](spec--toolchain--commands--update) | Refreshes declared dependencies (`github:`, `path:`, or store) and updates `solix.lock` SHA-256 pins. |
| [`solix check`](spec--toolchain--commands--check) | Runs dependency resolution, lexing, parsing, and semantic binding over a project profile without emitting bytecode. |
| [`solix compile`](spec--toolchain--commands--compile) | Compiles raw `.slx` source files or a manifest package directly into a `.slxb` bytecode container. |
| [`solix build`](spec--toolchain--commands--build) | Executes the full declarative `manifest.yaml` pipeline, native Cargo/CMake builds, and `.slxp` packaging. |
| [`solix run`](spec--toolchain--commands--run) | Executes `.slxb` binaries, `.slxp` packages, or on-the-fly `.slx` sources on the Solix VM and JIT. |
| [`solix test`](spec--toolchain--commands--test) | Builds the `test` profile and executes discovered zero-argument `test_*` functions or test entrypoints. |
| [`solix clean`](spec--toolchain--commands--clean) | Removes `build/` output directories or intermediate `build/.cache/` artifacts with dry-run support. |
| [`solix install`](spec--toolchain--commands--install) | Installs `.slxp` packages, standalone `.slxb` binaries, bundled stdlib packages, or the VS Code extension. |
| [`solix uninstall`](spec--toolchain--commands--uninstall) | Removes installed packages or binaries from the local store with exact version and profile matching. |
| [`solix export`](spec--toolchain--commands--export) | Exports a built `.slxp` package bundle or standalone `.slxb` binary to a chosen destination path. |
| [`solix list`](spec--toolchain--commands--list) | Lists, filters, sorts, and optionally serializes to JSON all packages in the local store. |
| [`solix info`](spec--toolchain--commands--info) | Inspects container metadata, export manifests, reconstructed `.slx` API headers, and bytecode disassembly. |
| [`solix fmt`](spec--toolchain--commands--fmt) | Formats Solix source files according to official style conventions or verifies formatting in CI. |
| [`solix doc`](spec--toolchain--commands--doc) | Generates static HTML or Markdown API documentation from Solix source doc comments. |
| [`solix wiki`](spec--toolchain--commands--wiki) | Opens, searches, or exports the bundled offline Solix documentation portal. |
| [`solix lsp`](spec--toolchain--commands--lsp) | Launches the Language Server Protocol (LSP 3.17) daemon over stdio for editor integration. |
| [`solix dap`](spec--toolchain--commands--dap) | Launches the Debug Adapter Protocol (DAP) server over stdio or TCP for interactive debugging. |

---

## References

### Uses / Redirects To
- [`solix new`](spec--toolchain--commands--new) — Documents project and dual-mode native subproject scaffolding.
- [`solix init`](spec--toolchain--commands--init) — Documents non-destructive `manifest.yaml` initialization in existing directories.
- [`solix add`](spec--toolchain--commands--add) — Documents dependency resolution and `manifest.yaml` registration.
- [`solix check`](spec--toolchain--commands--check) — Documents semantic and dependency verification without bytecode emission.
- [`solix compile`](spec--toolchain--commands--compile) — Documents direct `.slxb` bytecode compilation for sources and packages.
- [`solix build`](spec--toolchain--commands--build) — Documents declarative project builds, native compilation, and `.slxp` packaging.
- [`solix run`](spec--toolchain--commands--run) — Documents virtual machine and Cranelift JIT execution for binaries, packages, and sources.
- [`solix test`](spec--toolchain--commands--test) — Documents test discovery and execution under the `test` profile.
- [`solix clean`](spec--toolchain--commands--clean) — Documents build artifact and intermediate cache cleanup.
- [`solix install`](spec--toolchain--commands--install) — Documents local store, bundled stdlib, and VS Code extension installation.
- [`solix uninstall`](spec--toolchain--commands--uninstall) — Documents exact package and binary removal from the local store.
- [`solix export`](spec--toolchain--commands--export) — Documents exporting `.slxp` packages and `.slxb` binaries.
- [`solix list`](spec--toolchain--commands--list) — Documents local package store inventory, filtering, and sorting.
- [`solix info`](spec--toolchain--commands--info) — Documents binary container inspection, API extraction, and disassembly.
- [`solix fmt`](spec--toolchain--commands--fmt) — Documents official Solix source code formatting.
- [`solix doc`](spec--toolchain--commands--doc) — Documents static HTML and Markdown API documentation generation.
- [`solix wiki`](spec--toolchain--commands--wiki) — Documents launching and exporting the bundled offline documentation portal.
- [`solix lsp`](spec--toolchain--commands--lsp) — Documents the Language Server Protocol daemon.
- [`solix dap`](spec--toolchain--commands--dap) — Documents the Debug Adapter Protocol server.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Specifies top-level `clap` parsing and command dispatch.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain specification directory linking to the command reference.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory user guide introducing the core CLI workflow.
- [CLI Lifecycle Runner](spec--cicd--verification--cli_lifecycle_runner) — End-to-end CI verification harness exercising these subcommands.
