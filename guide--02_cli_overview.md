> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/guide/02_cli_overview.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 02. Solix CLI Overview

> [!TIP]
> This guide highlights the everyday `solix` commands with their most essential arguments. For every flag, default, and internal mechanic, follow the specification links to [Toolchain Architecture](architecture--toolchain) and [CLI Commands](spec--toolchain--commands--README).

The `solix` CLI serves as your single entry point for creating projects, managing dependencies, type-checking, compiling bytecode, running packages, and browsing documentation. Rather than memorizing every option up front, start with the core commands below and consult the linked command specs whenever you need advanced flags.

## Project Lifecycle

A typical Solix workflow moves from scaffolding a project (`new` or `init`) and adding dependencies (`add`), through fast static validation (`check`), to building distributable `.slxp` packages (`build`) or standalone `.slxb` bytecode (`compile`). You can then execute programs with `run`, run unit tests with `test`, and remove generated artifacts with `clean`.

| Task | Starter Command | Full Reference |
| :--- | :--- | :--- |
| Create a new package project | `solix new my_app` | [new](spec--toolchain--commands--new) |
| Initialize `manifest.yaml` in current folder | `solix init` | [init](spec--toolchain--commands--init) |
| Add a dependency | `solix add <pkg>@<ver>` | [add](spec--toolchain--commands--add) |
| Type-check without emitting bytecode | `solix check` | [check](spec--toolchain--commands--check) |
| Compile sources to `.slxb` | `solix compile source src/main.slx -o app.slxb` | [compile](spec--toolchain--commands--compile) |
| Build `.slxp` package via `manifest.yaml` | `solix build` | [build](spec--toolchain--commands--build) |
| Run a `.slxp`, `.slxb`, or `.slx` file | `solix run package build/release/my_app.slxp` | [run](spec--toolchain--commands--run) |
| Execute project `test_*` functions | `solix test` | [test](spec--toolchain--commands--test) |
| Clean generated `build/` outputs | `solix clean` | [clean](spec--toolchain--commands--clean) |

## Package Store & Utilities

Beyond building and running code, `solix` manages your local `~/.solix/` package store (`install`, `uninstall`, `list`, `export`), inspects compiled binaries (`info`), formats source files (`fmt`), generates API reference pages from `///` doc comments (`doc`), and launches the bundled offline documentation portal (`wiki`).

| Task | Starter Command | Full Reference |
| :--- | :--- | :--- |
| Install `.slxp` package or `--vscode` | `solix install build/release/my_app.slxp` | [install](spec--toolchain--commands--install) |
| Remove an installed package | `solix uninstall my_app` | [uninstall](spec--toolchain--commands--uninstall) |
| Export `.slxp` or standalone `.slxb` | `solix export package . -o dist/` | [export](spec--toolchain--commands--export) |
| List installed packages & binaries | `solix list` | [list](spec--toolchain--commands--list) |
| Inspect binary metadata or disassembly | `solix info app.slxb` | [info](spec--toolchain--commands--info) |
| Format Solix source files | `solix fmt src/` | [fmt](spec--toolchain--commands--fmt) |
| Generate API docs from `///` comments | `solix doc` | [doc](spec--toolchain--commands--doc) |
| Open bundled offline HTML docs | `solix wiki` | [wiki](spec--toolchain--commands--wiki) |

> [!NOTE]
> Background IDE integration protocols are launched automatically by editor extensions rather than typed manually in a terminal; their contracts are documented separately under [Services Specs](spec--toolchain--services--README).

---

## Next & Further Reading
- Next Tutorial: [Hello World Project](guide--03_hello_world)
- Deep Reference: [Toolchain Architecture](architecture--toolchain) · [Compilation Architecture](architecture--compilation) · [Runtime Architecture](architecture--runtime)
