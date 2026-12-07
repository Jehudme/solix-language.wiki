> **Documentation Snapshot:** Published for **Solix v3.5.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.5.0/docs/spec/toolchain/services/vscode/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# VS Code Extension Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`editors/vscode/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/editors/vscode) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix Visual Studio Code extension (`solix`, version `3.4.0` under [`editors/vscode/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/editors/vscode)) integrates the Solix compiler, package manager, Language Server Protocol server, and Debug Adapter Protocol runtime into a unified editor experience. Rather than reimplementing lexing, semantic analysis, or bytecode execution in TypeScript, the extension acts as a thin, resilient orchestration client over the native `solix` toolchain binary, delegating language intelligence to `solix lsp`, interactive debugging to `solix dap`, and project builds or artifact inspection to `solix build`, `solix run`, and `solix info`.

During activation, the extension discovers the local `solix` executable across user-configured settings, standard installation directories, and `PATH`, validates SemVer compatibility against the configured major and minimum version constraints, and starts a `vscode-languageclient` (`^11.0.1`) session over standard I/O. It simultaneously registers client-side workspace commands, virtual read-only document providers for bytecode disassembly and synthesized public APIs, integrated build/run task definitions, zero-configuration debug launchers, and TextMate syntax grammars for `.slx` and `.slxdasm` files.

> [!NOTE]
> Protocol-level semantics for editor intelligence and debugging live in the sibling service specifications: inspect the [LSP Index](spec--toolchain--services--lsp--README) for JSON-RPC 3.17 capabilities and the [DAP Index](spec--toolchain--services--dap--README) for breakpoint and VM inspection contracts. For project configuration schemas consumed during workspace discovery, see [Manifest Schema](spec--compilation--project_config--manifest_schema).

Distribution and installation are handled directly by the toolchain CLI via [`solix install --vscode`](spec--toolchain--commands--install), which locates the packaged `solix-language.vsix` archive and installs it into `code`, `codium`, or `cursor`. Automated verification spans unit/contract/grammar checks, live JSON-RPC stdio wire suites (`npm test`), and headless VS Code Extension Host E2E tests via `@vscode/test-electron` (`npm run test:e2e`).

## Extension Modules

| Module | Source File | Responsibility | Specification |
| :--- | :--- | :--- | :--- |
| **Extension Entrypoint** | `src/extension.ts`, `package.json` | Activation events, toolchain binary discovery, SemVer checks, `LanguageClient` lifecycle, and subsystem registration | [VS Code Extension Entrypoint (`extension.ts`)](spec--toolchain--services--vscode--extension) |
| **Manifest Discovery** | `src/manifest.ts` | Upward `manifest.yaml`/`manifest.yml`/`manifest.toml` root discovery, profile parsing, `.slxp`/`.slxarc` resolution, and CLI arg builders | [Workspace Manifest & Profile Discovery (`manifest.ts`)](spec--toolchain--services--vscode--manifest_discovery) |
| **Extension Commands** | `src/commands.ts` | Interactive run/test/build/sync commands, profile status bar switcher, virtual `solix-disasm://` and `solix-api://` providers, and server restart | [Extension Commands (`commands.ts`)](spec--toolchain--services--vscode--commands) |
| **Task Provider** | `src/tasks.ts` | Integrated VS Code `solix` task definitions for debug/release/test builds and application execution | [Build & Run Task Provider (`tasks.ts`)](spec--toolchain--services--vscode--tasks) |
| **Debug Client** | `src/debug.ts` | TCP terminal or headless stdio `solix dap` spawning, zero-config `F5` resolution, pre-launch builds, and inline variable values | [DAP Debug Adapter Client (`debug.ts`)](spec--toolchain--services--vscode--debug_client) |
| **Grammars & Snippets** | `syntaxes/`, `language-configuration.json`, `snippets/` | TextMate scopes for `.slx` and `.slxdasm`, bracket/comment/indentation rules, and 19 Solix code snippets | [TextMate Syntax Grammars & Snippets](spec--toolchain--services--vscode--grammars) |

---

## References

### Uses / Redirects To
- [VS Code Extension Entrypoint (`extension.ts`)](spec--toolchain--services--vscode--extension) — Specifies activation events, toolchain discovery, version verification, and `LanguageClient` lifecycle management.
- [Workspace Manifest & Profile Discovery (`manifest.ts`)](spec--toolchain--services--vscode--manifest_discovery) — Specifies project root traversal, profile extraction, and `.slxp`/`.slxarc` artifact path resolution.
- [Extension Commands (`commands.ts`)](spec--toolchain--services--vscode--commands) — Specifies all registered `solix.*` commands, shell-aware terminal execution, and virtual inspection document providers.
- [Build & Run Task Provider (`tasks.ts`)](spec--toolchain--services--vscode--tasks) — Specifies `SolixTaskProvider` task generation and `tasks.json` resolution.
- [DAP Debug Adapter Client (`debug.ts`)](spec--toolchain--services--vscode--debug_client) — Specifies `SolixDebugAdapterDescriptorFactory`, `SolixDebugConfigurationProvider`, and `SolixInlineValuesProvider`.
- [TextMate Syntax Grammars & Snippets](spec--toolchain--services--vscode--grammars) — Specifies TextMate scopes, editor language configuration, and snippet templates.
- [LSP Index](spec--toolchain--services--lsp--README) — Documents the `solix lsp` JSON-RPC 3.17 language server spawned by the extension.
- [DAP Index](spec--toolchain--services--dap--README) — Documents the `solix dap` debug adapter protocol server spawned by the debug client.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Defines the `manifest.yaml` structure parsed by workspace discovery and commands.

### Used By / Referenced From
- [Services Index](spec--toolchain--services--README) — Organizes LSP, DAP, and VS Code extension specifications under the `toolchain` architecture.
- [`solix install`](spec--toolchain--commands--install) — Documents how `solix install --vscode` installs the packaged `solix-language.vsix` archive into local editors.
