> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/lsp.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix lsp` — Language Server Protocol Daemon

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/lsp.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Launches `solix-lsp` over stdio for IDE autocompletion, hover, signature help, inlay hints, diagnostics, navigation, semantic tokens, symbols, rename, and formatting.

### Synopsis
```bash
solix lsp [--stdio] [PATH] [--pkg-dir <DIR>]
```
* **Note:** Intended for IDEs (VS Code / Neovim / Helix) rather than manual invocation.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [LSP Protocol Index](spec--toolchain--services--lsp--README) — JSON-RPC server capabilities.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
