> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/vscode/extension.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# VS Code Extension Entrypoint (`extension.ts`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `editors/vscode/src/extension.ts` |
| **Last Verified** | `2026-12-03` |

## Summary
Initializes the `vscode-languageclient` (`^11.0.1`) connection to `solix lsp`, registers commands/tasks/debug providers, and monitors `manifest.yaml` changes.

## Extension Contract
* Initializes the `vscode-languageclient` (`^11.0.1`) connection to `solix lsp`, registers commands/tasks/debug providers, and monitors `manifest.yaml` changes.

---

## References

### Uses / Redirects To
- [VS Code Index](spec--toolchain--services--vscode--README) — Parent VS Code extension group.

### Used By / Referenced From
- [VS Code Index](spec--toolchain--services--vscode--README) — Parent VS Code extension group.
