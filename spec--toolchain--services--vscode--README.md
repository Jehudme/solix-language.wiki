> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/vscode/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# VS Code Extension Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`editors/vscode/`](../../../../../../editors/vscode/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies the official Solix Visual Studio Code extension (`editors/vscode`), client commands, debugger integration, task providers, and TextMate grammars.

## Extension Modules

- [VS Code Extension Entrypoint (`extension.ts`)](spec--toolchain--services--vscode--extension) — Initializes the `vscode-languageclient` (`^11.0.1`) connection to `solix lsp`, registers commands/tasks/debug providers, and monitors `manifest.yaml` changes.
- [Extension Commands (`commands.ts`)](spec--toolchain--services--vscode--commands) — Implements `solix.runMain`, `solix.debugMain`, `solix.runTest`, `solix.debugTest`, `solix.buildProject`, `solix.syncPackages`, `solix.showDisassembly`, `solix.showSynthesizedApi`, `solix.selectProfile`, and `solix.restartServer`.
- [DAP Debug Adapter Client (`debug.ts`)](spec--toolchain--services--vscode--debug_client) — Spawns `solix dap` sessions for `solix` debug configurations and maps active profile/entry launch settings cleanly.
- [Build & Run Task Provider (`tasks.ts`)](spec--toolchain--services--vscode--tasks) — Provides integrated VS Code build/test/clean tasks backed by `solix build` and `solix test`.
- [Workspace Manifest & Profile Discovery (`manifest.ts`)](spec--toolchain--services--vscode--manifest_discovery) — Detects `manifest.yaml` projects in workspace folders, surfaces profile pickers, and resolves toolchain binary paths.
- [TextMate Syntax Grammars & Snippets](spec--toolchain--services--vscode--grammars) — Defines TextMate scopes for `.slx` (`solix.tmLanguage.json`), `.slxdasm`/`.slxasm` (`solix-disasm.tmLanguage.json`), `language-configuration.json`, and `snippets/solix.code-snippets`.

---

## References

### Uses / Redirects To
- [VS Code Extension Entrypoint (`extension.ts`)](spec--toolchain--services--vscode--extension) — Initializes the `vscode-languageclient` (`^11.0.1`) connection to `solix lsp`, registers c
- [Extension Commands (`commands.ts`)](spec--toolchain--services--vscode--commands) — Implements `solix.runMain`, `solix.debugMain`, `solix.runTest`, `solix.debugTest`, `solix.
- [DAP Debug Adapter Client (`debug.ts`)](spec--toolchain--services--vscode--debug_client) — Spawns `solix dap` sessions for `solix` debug configurations and maps active profile/entry
- [Build & Run Task Provider (`tasks.ts`)](spec--toolchain--services--vscode--tasks) — Provides integrated VS Code build/test/clean tasks backed by `solix build` and `solix test
- [Workspace Manifest & Profile Discovery (`manifest.ts`)](spec--toolchain--services--vscode--manifest_discovery) — Detects `manifest.yaml` projects in workspace folders, surfaces profile pickers, and resol
- [TextMate Syntax Grammars & Snippets](spec--toolchain--services--vscode--grammars) — Defines TextMate scopes for `.slx` (`solix.tmLanguage.json`), `.slxdasm`/`.slxasm` (`solix
- [LSP Index](spec--toolchain--services--lsp--README) — Language server backend.
- [DAP Index](spec--toolchain--services--dap--README) — Debug adapter backend.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Discovered project manifests.

### Used By / Referenced From
- [Services Index](spec--toolchain--services--README) — Parent services group.
- [Install Command](spec--toolchain--commands--install) — Installs extension via `solix install --vscode`.
