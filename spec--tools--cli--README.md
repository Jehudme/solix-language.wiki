> **Documentation Snapshot:** Published for **Solix v3.3.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.3.0/docs/spec/tools/cli/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix CLI & Toolchain Specification

The Solix toolchain provides a unified command-line executable (`solix`) designed for compiling, building, executing, scaffolding, inspecting, and managing Solix projects and packages across Linux, macOS, and Windows.

---

## Table of Contents

1. [Architecture & Philosophy](#architecture--philosophy)
2. [Global Invocation Syntax](#global-invocation-syntax)
3. [Subcommand Matrix](#subcommand-matrix)
4. [Environment Variables](#environment-variables)
5. [Standard Exit Codes](#standard-exit-codes)
6. [Detailed Subcommand Specifications](#detailed-subcommand-specifications)

---

## Architecture & Philosophy

The Solix CLI is designed around three core principles:

1. **Subcommand Modularity**: Every task is encapsulated in a dedicated, self-contained subcommand with clear option validation, deterministic error handling, and structured diagnostics.
2. **Deterministic Artifact Placement**: Source code compilation and project builds emit output binaries into explicit, predictable locations (`build/<profile>/<name>.slxp` or `<name>.slxb`) without implicit system mutations.
3. **Isolated Package Management**: Package operations (`install`, `uninstall`, `list`) operate within an isolated, cross-platform user storage location (`~/.solix/packages`) governed by semantic versioning.

---

## Global Invocation Syntax

```bash
solix <subcommand> [options] [arguments...]
```

To display toolchain help or help for a specific subcommand:
```bash
solix --help
solix <subcommand> --help
```

---

## Subcommand Matrix

| Subcommand | Description | Specification Link |
|---|---|---|
| [`new`](spec--tools--cli--new) | Scaffolds a new Solix project workspace with build automation, test harness, and native bridge | [new.md](spec--tools--cli--new) |
| [`init`](spec--tools--cli--init) | Initializes a `manifest.yaml` in an existing directory without overwriting sources | [init.md](spec--tools--cli--init) |
| [`add`](spec--tools--cli--add) | Adds a package dependency to the project's `manifest.yaml` | [add.md](spec--tools--cli--add) |
| [`compile`](spec--tools--cli--compile) | Compiles `.slx` source files into an executable binary container (`.slxb`) | [compile.md](spec--tools--cli--compile) |
| [`build`](spec--tools--cli--build) | Orchestrates building a project and packages it into a package container (`.slxp`) | [build.md](spec--tools--cli--build) |
| [`check`](spec--tools--cli--check) | Type-checks a Solix project without emitting bytecode | [check.md](spec--tools--cli--check) |
| [`test`](spec--tools--cli--test) | Compiles and runs discovered `test_*` functions or `TestRunner::test` | [test.md](spec--tools--cli--test) |
| [`run`](spec--tools--cli--run) | Executes `.slxb` binaries, `.slxp` packages, or `.slx` source files on the 64-bit Register VM | [run.md](spec--tools--cli--run) |
| [`info`](spec--tools--cli--info) | Inspects metadata, export manifests, disassembly, or synthesized APIs of `.slxb` or `.slxp` | [info.md](spec--tools--cli--info) |
| [`install`](spec--tools--cli--install) | Installs a `.slxb` binary, `.slxp` package, or project directory into the local package store | [install.md](spec--tools--cli--install) |
| [`export`](spec--tools--cli--export) | Exports packages or compiled binary containers for distribution | [export.md](spec--tools--cli--export) |
| [`clean`](spec--tools--cli--clean) | Cleans project build artifacts and intermediate caches | [clean.md](spec--tools--cli--clean) |
| [`uninstall`](spec--tools--cli--uninstall) | Removes an installed package or specific version from the local package store | [uninstall.md](spec--tools--cli--uninstall) |
| [`list`](spec--tools--cli--list) | Lists all installed packages and versions in the local package store | [list.md](spec--tools--cli--list) |
| [`fmt`](spec--tools--cli--fmt) | Formats Solix source files cleanly to standardized 4-space style | [fmt.md](spec--tools--cli--fmt) |
| [`lsp`](spec--tools--cli--lsp) | Starts the Language Server Protocol (LSP) service over `--stdio` | [lsp.md](spec--tools--cli--lsp) |
| [`dap`](spec--tools--cli--dap) | Starts the Debug Adapter Protocol (DAP) service over `--stdio` or TCP | [dap.md](spec--tools--cli--dap) |
| [`doc`](spec--tools--cli--doc) | Generates API documentation from source code comments in HTML or Markdown | [doc.md](spec--tools--cli--doc) |
| [`wiki`](spec--tools--cli--wiki) | Opens the bundled versioned offline HTML documentation portal in your browser | [wiki.md](spec--tools--cli--wiki) |

---

## Environment Variables

| Variable | Description | Default Value |
|---|---|---|
| `SOLIX_PKG_DIR` | Root directory for local package installations | Linux/macOS: `~/.solix/packages`<br>Windows: `%USERPROFILE%\.solix\packages` |
| `SOLIX_RESOURCE_ROOT` | Root directory for bundled application resources | Auto-configured when executing `.slxp` packages; falls back to `<cwd>/resources` |
| `SOLIX_BIN` | Explicit override path to the `solix` executable for build scripts | Current executable path or `PATH` discovery |

---

## Standard Exit Codes

| Exit Code | Classification | Meaning |
|---|---|---|
| `0` | Success | Command completed successfully with no errors |
| `1` | Error | Syntax error, semantic error, file not found, or unhandled runtime fault |
| `N` (`N > 1`) | Application Exit | Non-zero exit code explicitly returned by the Solix program's `main()` method |

---

## Detailed Subcommand Specifications

- [**`new` Subcommand**](spec--tools--cli--new): Project scaffolding, applications, libraries (`--lib`), dual-mode C/C++/Rust native bridges (`--native`, `new native`), and pure Solix projects (`--no-native`).
- [**`init` Subcommand**](spec--tools--cli--init): Initializing `manifest.yaml` in an existing directory without overwriting sources.
- [**`add` Subcommand**](spec--tools--cli--add): Adding package dependencies (`<name>@<version>`) to `manifest.yaml`.
- [**`compile` Subcommand**](spec--tools--cli--compile): Multi-file compilation, static linking (`--static`), syntax checking (`--check`), and performance telemetry.
- [**`build` Subcommand**](spec--tools--cli--build): Profile-driven (`--release`, `--debug`, `--test`) build orchestration and `.slxp` package generation.
- [**`check` Subcommand**](spec--tools--cli--check): Fast type-checking across project sources without emitting bytecode.
- [**`test` Subcommand**](spec--tools--cli--test): Compiling and executing `test_*` functions and test runners.
- [**`run` Subcommand**](spec--tools--cli--run): VM runtime execution, direct `.slx` execution, `.slxp` package ingestion, and guest argument passing.
- [**`info` Subcommand**](spec--tools--cli--info): Disassembly (`--disasm`), API reconstruction (`--api`), and JSON manifest extraction (`--json`).
- [**`install` Subcommand**](spec--tools--cli--install): Installing `.slxb` and `.slxp` packages into the local store.
- [**`export` Subcommand**](spec--tools--cli--export): Exporting `.slxp` packages and standalone `.slxb` binaries for distribution.
- [**`clean` Subcommand**](spec--tools--cli--clean): Cleaning project build artifacts (`build/`) and intermediate caches (`build/.cache/`).
- [**`uninstall` Subcommand**](spec--tools--cli--uninstall): Removing packages and versions from the local store.
- [**`list` Subcommand**](spec--tools--cli--list): Listing installed packages with tabular and `--json` formatting.
- [**`fmt` Subcommand**](spec--tools--cli--fmt): Formatting `.slx` source files and checking style compliance (`--check`).
- [**`lsp` Subcommand**](spec--tools--cli--lsp): Starting the LSP 3.17 language server (`--stdio`, `--pkg-dir`).
- [**`dap` Subcommand**](spec--tools--cli--dap): Starting the Debug Adapter Protocol server (`--stdio`, `--port`).
- [**`doc` Subcommand**](spec--tools--cli--doc): Generating static HTML and Markdown API documentation with doc comment parsing.
- [**`wiki` Subcommand**](spec--tools--cli--wiki): Launching or exporting the bundled versioned offline documentation portal.
- [**Project Manifest (`manifest.yaml`) Specification**](spec--tools--cli--manifest): Complete schema documentation for project manifests.
