> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/toolchain/services/vscode/extension.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# VS Code Extension Entrypoint (`extension.ts`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`editors/vscode/src/extension.ts`](https://github.com/Jehudme/solix-language/blob/v3.8.0/editors/vscode/src/extension.ts), [`editors/vscode/package.json`](https://github.com/Jehudme/solix-language/blob/v3.8.0/editors/vscode/package.json) |
| **Last Verified** | `2026-12-05` |

## Summary

The extension entrypoint in [`editors/vscode/src/extension.ts`](https://github.com/Jehudme/solix-language/blob/v3.8.0/editors/vscode/src/extension.ts) orchestrates the full lifecycle of the Solix Visual Studio Code extension (`solix` `3.4.0`, targeting `vscode` `^1.146.0`), from locating a compatible `solix` toolchain binary on the host machine to starting the Language Server Protocol client and wiring every editor subsystem into VS Code's extension host. Because Solix ships its compiler, package manager, language server, and debug adapter inside a single native CLI binary (`solix`), the entrypoint centralizes binary discovery and version validation once at activation time and passes the resolved binary path down to downstream modules.

Mechanically, `activate(extensionContext)` creates a dedicated `LogOutputChannel` named `Solix Language Server`, resolves both the LSP executable and the general toolchain executable via `findSolixBinaries`, verifies semantic version compatibility by spawning `solix --version`, and launches a `vscode-languageclient` (`^11.0.1`) `LanguageClient` over standard I/O. Alongside the language client, `activate` binds a right-aligned status bar indicator to `solix.restartServer`, registers all client commands via [`Extension Commands`](spec--toolchain--services--vscode--commands), registers [`Build & Run Task Provider`](spec--toolchain--services--vscode--tasks), and registers the debug adapter factory, configuration provider, and inline-values provider defined in [`DAP Debug Adapter Client`](spec--toolchain--services--vscode--debug_client).

> [!NOTE]
> The extension expects `solix lsp` to speak LSP 3.17 over `--stdio` by default. For server-side JSON-RPC capabilities, diagnostics, and workspace indexing behavior, see the [LSP Index](spec--toolchain--services--lsp--README) and [`solix lsp`](spec--toolchain--commands--lsp).

## Activation Events & Extension Manifest

The extension manifest in [`editors/vscode/package.json`](https://github.com/Jehudme/solix-language/blob/v3.8.0/editors/vscode/package.json) declares lazy activation triggers so the extension host loads `./build/dist/extension.js` only when Solix workflows are needed. Activation fires on `onLanguage:solix`, on `onDebug`, or upon invoking any of the ten contributed `onCommand:solix.*` commands (`solix.runMain`, `solix.debugMain`, `solix.runTest`, `solix.debugTest`, `solix.buildProject`, `solix.syncPackages`, `solix.showDisassembly`, `solix.showSynthesizedApi`, `solix.selectProfile`, and `solix.restartServer`).

Under `contributes`, `package.json` registers two language identifiers—`solix` for `.slx` source files (bound to `./language-configuration.json`) and `solix-disasm` for `.slxdasm` disassembly buffers—paired with their TextMate grammars and snippets documented in [TextMate Syntax Grammars & Snippets](spec--toolchain--services--vscode--grammars). It also contributes an `editor/title` navigation menu group (`navigation@1` through `navigation@5`) gated by `resourceExtname == .slx` for quick access to build, run, debug, test, and disassembly actions, enables `breakpoints` for the `solix` language, declares the `solix` debugger launch schema and `solix` task definition schema, and exposes six workspace settings under the `solix.*` namespace.

Those six settings govern binary resolution, server launch arguments, version gating, and protocol tracing. Specifically, `solix.lsp.path` (default `""`) overrides the LSP binary path, `solix.lsp.arguments` (default `["lsp", "--stdio"]`) specifies CLI arguments passed when `isToolchain` is true, `solix.toolchain.path` (default `""`) overrides the `solix` CLI path, `solix.toolchain.compatibleMajor` (default `3`) sets the required major version, `solix.toolchain.minVersion` (default `"3.0.0"`) sets the recommended minimum SemVer version, and `solix.trace.server` (default `"off"`, enum `off | messages | verbose`) controls JSON-RPC message tracing.

## Binary Discovery & Version Compatibility

Binary resolution separates the general `solix` toolchain binary (`findToolchainBinary`) from the LSP server binary (`findSolixBinaries`) so developers can point `solix.lsp.path` at a standalone `solix-lsp` development build without disrupting `build`, `run`, or `dap` invocations. `findToolchainBinary` checks `solix.toolchain.path` first; if unset or blank, it probes `getBinaryCandidates(os.homedir())` in order—`~/.local/bin/solix`, `~/.cargo/bin/solix`, and `~/.solix/bin/solix` (using `solix.exe` on `win32`)—and finally falls back to bare `solix` (or `solix.exe`) on the system `PATH`.

`findSolixBinaries` resolves `lspBinaryPath` using a four-step precedence chain:
1. If `solix.lsp.path` is non-empty, it uses that path directly and sets `isToolchain` to `false` only when the path ends with `solix-lsp` or `solix-lsp.exe` (case-insensitive), suppressing `solix.lsp.arguments` for standalone server binaries.
2. Otherwise, if `solix.toolchain.path` is non-empty and passes `isLspCapableToolchain` (a synchronous `spawnSync(binaryPath, ['lsp', '--help'])` with a `2000` ms timeout returning exit status `0`), it reuses that toolchain binary for LSP.
3. Otherwise, it scans the standard user binary locations (`~/.local/bin`, `~/.cargo/bin`, `~/.solix/bin`) for an existing file that passes `isLspCapableToolchain`.
4. Finally, it falls back to `solix` (or `solix.exe`) on `PATH` with `isToolchain: true`.

Once `toolchainBinaryPath` is selected, `activate` runs `solix --version` synchronously with a `3000` ms timeout. If `spawnSync` fails with `ENOENT`, the extension displays a warning notification offering a link to the installation guide. If `stdout` succeeds, `parseToolchainVersionOutput` extracts SemVer components via `/(?:solix(?:-toolchain)?\s+)?v?(\d+)\.(\d+)\.(\d+)/i`, and `checkToolchainCompatibility` compares them against `solix.toolchain.compatibleMajor` (default `3`) and `solix.toolchain.minVersion` (default `"3.0.0"`). A major version mismatch logs a warning and raises a modal warning notification (`isMajorMismatch: true`), whereas an older minor or patch version below `minVersion` logs a compatibility advisory to the `Solix Language Server` output channel while allowing activation to continue.

> [!IMPORTANT]
> Only a major version mismatch triggers a user-facing compatibility warning banner; minor/patch versions below `solix.toolchain.minVersion` still activate the client so older toolchains remain usable with a logged diagnostic.

## Language Client Lifecycle & File Synchronization

After binary discovery, `activate` constructs `ServerOptions` targeting `lspBinaryPath` with `serverArguments` (`solix.lsp.arguments` when `isToolchain` is true, or `[]` for standalone `solix-lsp`) and injects `RUST_BACKTRACE: '1'` into the child process environment so Rust panics produce diagnostic traces in the output channel. `LanguageClientOptions` registers document synchronization for `{ scheme: 'file', language: 'solix' }`, `{ scheme: 'untitled', language: 'solix' }`, and `{ scheme: 'solix-api', language: 'solix' }`, routes server logs to `outputChannel`, and attaches a workspace `FileSystemWatcher` matching `**/{*.slx,manifest.yaml,manifest.yml,manifest.toml}` so manifest edits and source file changes propagate to the server.

A right-aligned `StatusBarItem` (priority `100`, bound to `solix.restartServer`) tracks `LanguageClient.onDidChangeState` transitions: `State.Starting` displays `$(sync~spin) Solix LSP`, `State.Running` displays `$(check) Solix LSP`, and `State.Stopped` displays `$(circle-slash) Solix LSP`. Calling `languageClient.start()` initializes the JSON-RPC connection asynchronously and displays an error notification if startup fails. On extension shutdown, `deactivate()` disposes `statusBarItem` and awaits `languageClient.stop()`.

## Subsystem Registration & Packaging

Before starting the language client, `activate` wires the remaining extension subsystems using the same resolved `toolchainBinaryPath`. It invokes `registerSolixCommands(extensionContext, languageClient, toolchainBinaryPath)`, registers `SolixTaskProvider` under task type `'solix'`, registers `SolixDebugAdapterDescriptorFactory` and `SolixDebugConfigurationProvider` for debug type `'solix'`, and registers `SolixInlineValuesProvider` for language `'solix'`.

For distribution, `package.json` bundles `src/extension.ts` with `esbuild` (`--bundle --external:vscode --format=cjs --platform=node`) into `build/dist/extension.js`, and `npm run package` invokes `vsce package --no-dependencies -o build/solix-language.vsix`. That `.vsix` artifact is embedded into the Solix toolchain binary and installed locally by [`solix install --vscode`](spec--toolchain--commands--install).

---

## References

### Uses / Redirects To
- [VS Code Index](spec--toolchain--services--vscode--README) — Parent index organizing all VS Code extension module specifications.
- [Extension Commands (`commands.ts`)](spec--toolchain--services--vscode--commands) — Details the commands and virtual content providers registered by `registerSolixCommands`.
- [Build & Run Task Provider (`tasks.ts`)](spec--toolchain--services--vscode--tasks) — Details `SolixTaskProvider` registered under task type `'solix'`.
- [DAP Debug Adapter Client (`debug.ts`)](spec--toolchain--services--vscode--debug_client) — Details the debug adapter factory, configuration provider, and inline-values provider registered during activation.
- [TextMate Syntax Grammars & Snippets](spec--toolchain--services--vscode--grammars) — Details the `solix` and `solix-disasm` grammars, language configuration, and snippets declared in `package.json`.
- [LSP Index](spec--toolchain--services--lsp--README) — Specifies the `solix lsp` server launched via `vscode-languageclient`.
- [`solix lsp`](spec--toolchain--commands--lsp) — Documents the `solix lsp --stdio` CLI entrypoint invoked by the extension.

### Used By / Referenced From
- [VS Code Index](spec--toolchain--services--vscode--README) — Lists this specification as the primary extension entrypoint reference.
- [`solix install`](spec--toolchain--commands--install) — References this specification for `solix-language.vsix` extension packaging and installation.
