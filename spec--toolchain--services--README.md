> **Documentation Snapshot:** Published for **Solix v3.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.9.0/docs/spec/toolchain/services/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Editor Intelligence Services Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-lsp/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-lsp), [`crates/solix-dap/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-dap), [`editors/vscode/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/editors/vscode) |
| **Last Verified** | `2026-12-03` |

## Summary

The Editor Intelligence Services subsystem encompasses the long-running protocol servers and editor client integrations that expose Solix compiler semantics, bytecode debugging, and syntax tooling to interactive development environments. Rather than embedding compiler internals or virtual machine inspection logic directly inside IDE extensions, Solix isolates language intelligence and debug orchestration into dedicated Rust crates—[`solix-lsp`](spec--toolchain--services--lsp--README) and [`solix-dap`](spec--toolchain--services--dap--README)—that communicate over standard JSON-RPC and Debug Adapter Protocol streams while delegating editor UI presentation to the [Visual Studio Code Extension](spec--toolchain--services--vscode--README).

This separation ensures that every editor capable of speaking Language Server Protocol 3.17 or Debug Adapter Protocol receives identical diagnostics, symbol resolution, formatting, and breakpoint stepping behavior without duplicating parsing or VM state machines in TypeScript. Both protocol servers are launched directly by the `solix` CLI binary via [`solix lsp`](spec--toolchain--commands--lsp) and [`solix dap`](spec--toolchain--commands--dap) over standard input/output streams, allowing the toolchain binary to act as the single version-matched host for compiler analysis and runtime debugging.

> [!NOTE]
> The LSP and DAP services share the same underlying `manifest.yaml` project discovery and `CompilationContext` resolution rules as batch CLI commands, ensuring that diagnostics and runtime behavior observed in an editor match `solix build` and `solix run`. For CLI invocation flags and process startup details, see [LSP Command](spec--toolchain--commands--lsp) and [DAP Command](spec--toolchain--commands--dap).

## Service Subsystems

Each service subsystem lives in its own specification directory covering protocol lifecycle, state management, and individual feature contracts.

| Service | Protocol / Host | Core Responsibilities | Specification |
| :--- | :--- | :--- | :--- |
| **LSP Server (`solix-lsp`)** | LSP 3.17 over JSON-RPC (`stdio`) | Incremental document overlays, resilient AST caching, semantic diagnostics, completion, hover, signature help, navigation, symbols, semantic tokens, code actions, CodeLens, rename, hierarchy, folding, selection ranges, and formatting | [LSP Index](spec--toolchain--services--lsp--README) |
| **DAP Server (`solix-dap`)** | Debug Adapter Protocol (`stdio`) | Debug session launch/attach, breakpoint and exception management, stepping, stack frame and ARC heap inspection, and interactive expression evaluation | [DAP Index](spec--toolchain--services--dap--README) |
| **VS Code Extension** | VS Code Extension Host (TypeScript) | Extension activation, LSP/DAP client spawning, `manifest.yaml` project discovery, CodeLens command handlers, build/test task providers, and TextMate syntax grammars | [VS Code Index](spec--toolchain--services--vscode--README) |

---

## References

### Uses / Redirects To
- [LSP Index](spec--toolchain--services--lsp--README) — Indexes all Language Server Protocol 3.17 capability specifications implemented in `crates/solix-lsp/`.
- [DAP Index](spec--toolchain--services--dap--README) — Indexes all Debug Adapter Protocol specifications implemented in `crates/solix-dap/`.
- [VS Code Index](spec--toolchain--services--vscode--README) — Indexes the Visual Studio Code extension host integration, task providers, and TextMate grammars under `editors/vscode/`.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain specification directory organizing CLI commands, package store, tools, and editor services.
- [LSP Command](spec--toolchain--commands--lsp) — CLI subcommand specification that launches the `solix-lsp` stdio server.
- [DAP Command](spec--toolchain--commands--dap) — CLI subcommand specification that launches the `solix-dap` stdio server.
