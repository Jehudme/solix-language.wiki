> **Documentation Snapshot:** Published for **Solix v1.6.3** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.6.3/docs/wiki/commands/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix CLI Commands Reference

The Solix toolchain provides a unified command-line executable (`solix`) for project scaffolding, compilation, building, execution, container inspection, and package store management across Linux, macOS, and Windows.

---

## Subcommand Directory

| Subcommand | Purpose | Wiki Article | Formal Specification |
|---|---|---|---|
| `new` | Scaffolds application or library project workspaces | [Package Commands](wiki--commands--package-commands#1-solix-new) | [`docs/spec/tools/cli/new.md`](spec--tools--cli--new) |
| `compile` | Compiles `.slx` files into `.slxb` containers | [Compile & Build](wiki--commands--compile-and-build#1-solix-compile) | [`docs/spec/tools/cli/compile.md`](spec--tools--cli--compile) |
| `build` | Builds multi-file projects into `.slxarc` archives | [Compile & Build](wiki--commands--compile-and-build#2-solix-build) | [`docs/spec/tools/cli/build.md`](spec--tools--cli--build) |
| `run` | Executes `.slxb`, `.slxarc`, or `.slx` source files | [Run & Info](wiki--commands--run-and-info#1-solix-run) | [`docs/spec/tools/cli/run.md`](spec--tools--cli--run) |
| `info` | Inspects container metadata, disassembly, or APIs | [Run & Info](wiki--commands--run-and-info#2-solix-info) | [`docs/spec/tools/cli/info.md`](spec--tools--cli--info) |
| `install` | Installs `.slxb` or `.slxarc` into local store | [Package Commands](wiki--commands--package-commands#2-solix-install) | [`docs/spec/tools/cli/install.md`](spec--tools--cli--install) |
| `reinstall` | Reinstalls packages from recorded source directories | [Package Commands](wiki--commands--package-commands) | [`docs/spec/tools/cli/reinstall.md`](spec--tools--cli--reinstall) |
| `uninstall` | Removes packages or versions from local store | [Package Commands](wiki--commands--package-commands#3-solix-uninstall) | [`docs/spec/tools/cli/uninstall.md`](spec--tools--cli--uninstall) |
| `list` | Lists installed packages and versions | [Package Commands](wiki--commands--package-commands#4-solix-list) | [`docs/spec/tools/cli/list.md`](spec--tools--cli--list) |
| `clean` | Removes project build artifacts and intermediate caches | [Clean Command](spec--tools--cli--clean) | [`docs/spec/tools/cli/clean.md`](spec--tools--cli--clean) |
| `lsp` | Starts the 32-feature Solix Language Server | [LSP Reference](wiki--commands--lsp) | [`docs/spec/tools/lsp/protocol.md`](spec--tools--lsp--protocol) |
| `dap` | Starts the Solix Debug Adapter Protocol service | [DAP Reference](wiki--commands--dap) | [`docs/wiki/commands/dap.md`](wiki--commands--dap) |
| `fmt` | Formats Solix source code to specification | [Formatter Reference](wiki--commands--fmt) | [`docs/spec/tools/lsp/protocol.md`](spec--tools--lsp--protocol) |
| `doc` | Generates HTML or Markdown API docs from source | [Doc Generator Spec](spec--tools--cli--doc) | [`docs/spec/tools/cli/doc.md`](spec--tools--cli--doc) |
| `wiki` | Opens the bundled versioned offline docs portal | [Offline Wiki Spec](spec--tools--cli--wiki) | [`docs/spec/tools/cli/wiki.md`](spec--tools--cli--wiki) |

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
