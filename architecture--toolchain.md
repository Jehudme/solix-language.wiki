> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/architecture/toolchain.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Toolchain Architecture

| Field | Value |
| :--- | :--- |
| **Tier** | Architecture |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-toolchain), [`crates/solix-lsp/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-lsp), [`crates/solix-dap/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-dap), [`editors/vscode/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/editors/vscode) |
| **Last Verified** | `2026-12-03` |

## Summary
The Toolchain Architecture provides the unified `solix` CLI binary, local package store and extraction caches, 19 subcommand drivers, formatting/API-doc/offline-wiki tools, and IDE intelligence services (LSP server, DAP debugger, and Visual Studio Code extension).

> [!NOTE]
> The Toolchain Architecture owns user commands, local filesystem store state, and IDE protocols, while delegating compilation/bundling internals to [Compilation Architecture](architecture--compilation) and VM execution internals to [Runtime VM Architecture](architecture--runtime).

---

## Toolchain Control Plane

```mermaid
flowchart TD
    Cli["solix CLI Dispatcher (cli.rs)"] --> CfgCmds["check / compile / build / new / init / add -> Compilation"]
    Cli --> RunCmds["run / test -> Runtime VM"]
    Cli --> StoreCmds["install / uninstall / export / list / clean -> Package Store"]
    Cli --> InspectCmds["info -> Container & API Inspection"]
    Cli --> DevTools["fmt / doc / wiki -> Developer Tools"]
    Cli --> Services["lsp / dap -> IDE Protocol Servers & VS Code"]
```

* **CLI Driver & Telemetry:** `clap` command router (`19` subcommands), embedded release assets (`assets.rs`), subprocess wrapper (`process.rs`), and `--time` / `--metrics` telemetry reporters.
* **Local Package Store (`~/.solix/`):** Multi-version, profile-aware package store (`<name>-<profile>@<version>`), standalone binary installation, `registry.json` index, SHA-256 verification helpers, extraction caches, and automatic first-run bootstrap of bundled `solixlib`.
* **Developer Tools & IDE Services:** Opinionated source formatter (`solix fmt`), doc-comment generator (`solix doc`), offline HTML portal launcher (`solix wiki`), LSP 3.17 language server (`solix-lsp`), DAP debug server (`solix-dap`), and the official VS Code extension (`editors/vscode`).

---

## References

### Uses / Redirects To
- [Toolchain Specifications Index](spec--toolchain--README) — Entrypoint into CLI core, store, 19 commands, tools, and LSP/DAP/VS Code services.
- [Compilation Architecture](architecture--compilation) — Compiler, solver, manifest schema, and `.slxp` builder invoked by CLI & LSP.
- [Runtime VM Architecture](architecture--runtime) — VM loader, interpreter, JIT, and debugger hooks invoked by `run`, `test`, and `dap`.
- [Solixlib Architecture](architecture--solixlib) — Bundled standard library bootstrapped into the local store.
- [CLI Overview Tutorial](guide--02_cli_overview) — Beginner walkthrough of everyday CLI workflows.

### Used By / Referenced From
- [Architectures Index](architecture--README) — Top-level architecture hub.
- [Toolchain Specifications Index](spec--toolchain--README) — Child specification tree.
- [Installation Tutorial](guide--01_installation) — Verifies installed `solix --version` and store bootstrap.
- [CLI Lifecycle Runner Spec](spec--cicd--verification--cli_lifecycle_runner) — Tests all CLI workflows end-to-end.
