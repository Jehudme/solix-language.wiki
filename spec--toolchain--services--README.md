> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Editor Intelligence Services Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-lsp/`](../../../../../crates/solix-lsp/), [`crates/solix-dap/`](../../../../../crates/solix-dap/), [`editors/vscode/`](../../../../../editors/vscode/) |
| **Last Verified** | `2026-12-03` |

## Summary
Organizes Solix's Language Server Protocol (`solix-lsp`), Debug Adapter Protocol (`solix-dap`), and Visual Studio Code extension specifications.

## Service Subsystems

| Service | Scope | Link |
| :--- | :--- | :--- |
| **LSP Server** | JSON-RPC capabilities, workspace loading, diagnostics, completion, hover, navigation & formatting | [lsp/README.md](spec--toolchain--services--lsp--README) |
| **DAP Server** | Breakpoints, stepping, frame/heap inspection & interactive Watch evaluator | [dap/README.md](spec--toolchain--services--dap--README) |
| **VS Code Extension** | Activation, commands, CodeLens, tasks, manifest discovery & TextMate grammars | [vscode/README.md](spec--toolchain--services--vscode--README) |

---

## References

### Uses / Redirects To
- [LSP Index](spec--toolchain--services--lsp--README) — LSP 3.17 implementation specs.
- [DAP Index](spec--toolchain--services--dap--README) — Debug adapter protocol specs.
- [VS Code Index](spec--toolchain--services--vscode--README) — VS Code client & grammars specs.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain domain.
- [LSP Command](spec--toolchain--commands--lsp) — Launches LSP service.
- [DAP Command](spec--toolchain--commands--dap) — Launches DAP service.
