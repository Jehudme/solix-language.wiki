> **Documentation Snapshot:** Published for **Solix v3.3.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.3.0/docs/wiki/commands/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix CLI Commands Reference

The Solix toolchain provides a unified command-line executable (`solix`) for project scaffolding, compilation, building, execution, container inspection, and package store management across Linux, macOS, and Windows.

---

## Subcommand Directory

| Subcommand | Purpose | Wiki Article | Formal Specification |
|---|---|---|---|
| `new` | Scaffolds application or library project workspaces | [Package Commands](wiki--commands--package-commands#1-solix-new) | [`docs/spec/tools/cli/new.md`](spec--tools--cli--new) |
| `init` | Initializes `manifest.yaml` in an existing directory | [Utility Commands](wiki--commands--utility-commands) | [`docs/spec/tools/cli/init.md`](spec--tools--cli--init) |
| `add` | Adds a package dependency to `manifest.yaml` | [Utility Commands](wiki--commands--utility-commands) | [`docs/spec/tools/cli/add.md`](spec--tools--cli--add) |
| `compile` | Compiles `.slx` files into `.slxb` containers | [Compile & Build](wiki--commands--compile-and-build#1-solix-compile) | [`docs/spec/tools/cli/compile.md`](spec--tools--cli--compile) |
| `build` | Builds multi-file projects into `.slxp` packages | [Compile & Build](wiki--commands--compile-and-build#2-solix-build) | [`docs/spec/tools/cli/build.md`](spec--tools--cli--build) |
| `check` | Type-checks a Solix project without emitting bytecode | [Utility Commands](wiki--commands--utility-commands#1b-solix-check--solix-test) | [`docs/spec/tools/cli/check.md`](spec--tools--cli--check) |
| `test` | Compiles and runs `test_*` functions or `TestRunner::test` | [Utility Commands](wiki--commands--utility-commands#1b-solix-check--solix-test) | [`docs/spec/tools/cli/test.md`](spec--tools--cli--test) |
| `run` | Executes `.slxb`, `.slxp`, or `.slx` source files | [Run & Info](wiki--commands--run-and-info#1-solix-run) | [`docs/spec/tools/cli/run.md`](spec--tools--cli--run) |
| `info` | Inspects container metadata, disassembly, or APIs | [Run & Info](wiki--commands--run-and-info#2-solix-info) | [`docs/spec/tools/cli/info.md`](spec--tools--cli--info) |
| `install` | Installs `.slxb` or `.slxp` into local store | [Package Commands](wiki--commands--package-commands#2-solix-install) | [`docs/spec/tools/cli/install.md`](spec--tools--cli--install) |
| `export` | Exports packages or compiled binaries for distribution | [Package Commands](wiki--commands--package-commands) | [`docs/spec/tools/cli/export.md`](spec--tools--cli--export) |
| `uninstall` | Removes packages or versions from local store | [Package Commands](wiki--commands--package-commands#3-solix-uninstall) | [`docs/spec/tools/cli/uninstall.md`](spec--tools--cli--uninstall) |
| `list` | Lists installed packages and versions | [Package Commands](wiki--commands--package-commands#4-solix-list) | [`docs/spec/tools/cli/list.md`](spec--tools--cli--list) |
| `clean` | Removes project build artifacts and intermediate caches | [Utility Commands](wiki--commands--utility-commands#1-solix-clean) | [`docs/spec/tools/cli/clean.md`](spec--tools--cli--clean) |
| `lsp` | Starts the 32-feature Solix Language Server | [LSP Reference](wiki--commands--lsp) | [`docs/spec/tools/cli/lsp.md`](spec--tools--cli--lsp) |
| `dap` | Starts the Solix Debug Adapter Protocol service | [DAP Reference](wiki--commands--dap) | [`docs/spec/tools/cli/dap.md`](spec--tools--cli--dap) |
| `fmt` | Formats Solix source code to specification | [Formatter Reference](wiki--commands--fmt) | [`docs/spec/tools/cli/fmt.md`](spec--tools--cli--fmt) |
| `doc` | Generates HTML or Markdown API docs from source | [Utility Commands](wiki--commands--utility-commands#2-solix-doc) | [`docs/spec/tools/cli/doc.md`](spec--tools--cli--doc) |
| `wiki` | Opens the bundled versioned offline docs portal | [Utility Commands](wiki--commands--utility-commands#3-solix-wiki) | [`docs/spec/tools/cli/wiki.md`](spec--tools--cli--wiki) |

---

## Command Reference Sections

* [**`compile` & `build`**](wiki--commands--compile-and-build): Standalone file compilation, optimization profiles, and declarative `manifest.yaml` build orchestration.
* [**`run` & `info`**](wiki--commands--run-and-info): Executing bytecode containers, instant source execution, guest argument passing, and container inspection/disassembly.
* [**Package & Scaffolding Commands**](wiki--commands--package-commands): `solix new`, `solix new native`, `solix install`, `solix uninstall`, and `solix list`.
* [**`manifest.yaml` Wiki**](wiki--manifest): Complete guide to YAML anchors, self-contained profiles, `platforms`, hooks, and `natives`.
* [**FFI SDK Wiki**](wiki--ffi--README): C/C++ (`solix::ffi`) and Rust (`solix-ffi`) native bridge APIs.
* [**`clean` Command**](spec--tools--cli--clean): Cleaning project build artifacts (`build/`) and intermediate caches (`build/.cache/`).
* [**Language Server (`lsp`)**](wiki--commands--lsp): Official LSP 3.17 stdio server integration with editor engines.
* [**Debug Adapter (`dap`)**](wiki--commands--dap): Official Debug Adapter Protocol integration for interactive debugging.
* [**Code Formatter (`fmt`)**](wiki--commands--fmt): Standardized 4-space indentation and formatting checker.
