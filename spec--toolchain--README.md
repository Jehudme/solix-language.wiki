> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Toolchain Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/`](../../../../crates/solix-toolchain/), [`crates/solix-lsp/`](../../../../crates/solix-lsp/), [`crates/solix-dap/`](../../../../crates/solix-dap/), [`editors/vscode/`](../../../../editors/vscode/) |
| **Last Verified** | `2026-12-03` |

## Summary
Indexes the Solix CLI dispatcher, local package store & caches, 19 subcommand specs, formatting/doc/wiki developer tools, and LSP/DAP/VS Code services.

## Toolchain Subsystems

| Group | Scope | Link |
| :--- | :--- | :--- |
| **CLI Core** | `clap` entrypoint, subprocess runner, telemetry & embedded release assets | [cli/README.md](spec--toolchain--cli--README) |
| **Package Store** | `~/.solix/` store layout, caches, SHA-256 helpers, `registry.json` & bundled bootstrap | [store/README.md](spec--toolchain--store--README) |
| **CLI Commands** | Individual specifications for all 19 `solix` subcommands & flags | [commands/README.md](spec--toolchain--commands--README) |
| **Developer Tools** | Formatter (`fmt`), API doc generator (`doc`) & offline HTML portal (`wiki`) | [tools/README.md](spec--toolchain--tools--README) |
| **Editor Services** | Language Server (`lsp`), Debug Adapter (`dap`) & VS Code extension | [services/README.md](spec--toolchain--services--README) |

---

## References

### Uses / Redirects To
- [CLI Core Index](spec--toolchain--cli--README) — Root CLI parsing, process helpers & embedded assets.
- [Package Store Index](spec--toolchain--store--README) — Local store, caches & auto-bootstrap.
- [Commands Index](spec--toolchain--commands--README) — All 19 `solix` subcommands.
- [Tools Index](spec--toolchain--tools--README) — Formatter, API docs & offline HTML wiki.
- [Services Index](spec--toolchain--services--README) — LSP, DAP & VS Code extension.

### Used By / Referenced From
- [Toolchain Architecture](architecture--toolchain) — Parent domain architecture.
- [Specifications Hub](spec--README) — Top-level specifications tree.
- [CLI Core Index](spec--toolchain--cli--README) — Child group.
- [Package Store Index](spec--toolchain--store--README) — Child group.
- [Commands Index](spec--toolchain--commands--README) — Child group.
- [Tools Index](spec--toolchain--tools--README) — Child group.
- [Services Index](spec--toolchain--services--README) — Child group.
