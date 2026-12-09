> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/toolchain/services/vscode/commands.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Extension Commands (`commands.ts`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`editors/vscode/src/commands.ts`](https://github.com/Jehudme/solix-language/blob/v3.8.0/editors/vscode/src/commands.ts) |
| **Last Verified** | `2026-12-03` |

## Summary

The commands module in [`editors/vscode/src/commands.ts`](https://github.com/Jehudme/solix-language/blob/v3.8.0/editors/vscode/src/commands.ts) implements all interactive editor actions, status bar controls, and virtual inspection document providers exposed by the Solix VS Code extension. It bridges CodeLens triggers from `solix lsp`, editor title bar buttons, and Command Palette invocations to either the integrated VS Code terminal (for builds, package syncing, and program execution), the VS Code debug subsystem (for `F5` / CodeLens debugging), or background `solix info` invocations (for disassembly and synthesized public API previews).

Mechanically, `registerSolixCommands` maintains a module-scoped `activeBuildProfile` (defaulting to `'debug'`), creates two right-aligned status bar items for switching profiles and triggering builds, watches workspace manifests to keep the selected profile valid, and registers eleven commands (`solix.runMain`, `solix.debugMain`, `solix.runTest`, `solix.debugTest`, `solix.buildProject`, `solix.syncPackages`, `solix.selectProfile`, `solix.showDisassembly`, `solix.showSynthesizedApi`, `solix.restartServer`, and `solix.showReferences`). Terminal-backed commands reuse a single `vscode.Terminal` instance while it remains open and format shell-appropriate chained commands for PowerShell, `cmd.exe`, or POSIX shells.

> [!NOTE]
> Virtual inspection buffers (`solix-disasm://` and `solix-api://`) compile `.slx` sources into an isolated temporary `.slxb` container before invoking `solix info`, falling back to existing `build/` or staged cache artifacts if live compilation fails. See [`solix info`](spec--toolchain--commands--info) for the underlying disassembly and API output formats.

## Build Profile State & Status Bar Controls

`registerSolixCommands` initializes `activeBuildProfile` to `'debug'` and surfaces two status bar entries: `profileStatusBarItem` (alignment `Right`, priority `99`, displaying `$(tools) Solix: <profile>` and bound to `solix.selectProfile`) and `buildStatusBarItem` (alignment `Right`, priority `100`, displaying `$(gear) Build` and bound to `solix.buildProject`). Invoking `solix.selectProfile` calls `loadActiveProjectProfiles`—which resolves the enclosing project root via [`Workspace Manifest & Profile Discovery`](spec--toolchain--services--vscode--manifest_discovery) from either the active editor URI or the first workspace folder—and presents a `QuickPick` menu of discovered profiles. Selecting a profile updates `activeBuildProfile` and refreshes both status bar items.

To prevent stale profile selections when developers edit `manifest.yaml`, `manifest.yml`, or `manifest.toml`, `commands.ts` registers a `FileSystemWatcher` matching `**/manifest.{yaml,yml,toml}`. On `onDidChange` or `onDidCreate`, `syncSelectedProfileFromManifest` reloads the manifest's declared profiles and resets `activeBuildProfile` to the first available profile if the previously active profile no longer exists.

## Run, Test, Build & Debug Commands

Before launching any terminal or debug action, `solix.runMain`, `solix.debugMain`, `solix.runTest`, `solix.debugTest`, `solix.buildProject`, and `solix.syncPackages` call `vscode.workspace.saveAll(false)` so disk state matches editor buffers. Terminal-based commands obtain or recreate a reusable `vscode.Terminal` via `getOrCreateTerminal`, detect the user's configured shell with `detectTerminalShellKind` (`'powershell'`, `'cmd'`, or `'posix'`), and format command chains with `formatShellChainedCommands`:
- In PowerShell, directory changes use `Set-Location -LiteralPath "<root>"` and subsequent commands are guarded by `if ($?) { & "<exe>" <args> }` joined with `; `.
- In `cmd.exe`, directory changes use `cd /d "<root>"` and commands are joined with `&&`.
- In POSIX shells, directory changes use `cd "<root>"` and commands are joined with `&&`.

When `solix.runMain` or `solix.runTest` receives a CodeLens document URI argument (or falls back to the active editor) inside a project root, it chains `solix build --profile <profile>` with `solix run --profile <profile> "<artifact>"` (adding `--test` for `solix.runTest`), where `<artifact>` is resolved by `resolveArtifactPath`. Outside a manifest project, it invokes `solix run --profile <profile>` directly on the target `.slx` file. `solix.buildProject` and `solix.syncPackages` both invoke `solix build --profile <profile>` inside the detected `projectRoot`, ensuring declared dependencies are resolved and compiled.

The debug commands (`solix.debugMain` and `solix.debugTest`) resolve the target file path and call `vscode.debug.startDebugging` with `type: 'solix'`, `request: 'launch'`, `profile: activeBuildProfile`, `stopOnEntry: false`, and `testMode` set to `false` or `true` respectively. Execution then transfers to [`DAP Debug Adapter Client`](spec--toolchain--services--vscode--debug_client).

## Virtual Inspection Providers & Server Commands

`commands.ts` registers two read-only `vscode.TextDocumentContentProvider` implementations backed by `VirtualContentProvider`:
1. `solix-disasm://` (invoked by `solix.showDisassembly`, opening `<fsPath>.slxdasm` in `ViewColumn.Beside` with `preserveFocus: true`, running `solix info --disasm`).
2. `solix-api://` (invoked by `solix.showSynthesizedApi`, opening `<fsPath>.api.slx` in `ViewColumn.Beside` with `preserveFocus: true`, running `solix info --api`).

When `provideTextDocumentContent` receives a `.slx`-backed virtual URI, it creates a temporary directory (`os.tmpdir()/solix_inspect_*`), collects all `.slx` files under `<projectRoot>/src` (or uses the single file), extracts `--deps <name>@<version>[#<profile>]` and `--entry <entrypoint>` flags from the project manifest, and runs `solix compile ... -o inspect.slxb` with a `15000` ms timeout. If live compilation fails—such as while the user is mid-edit—it falls back to existing artifacts in `build/<profile>/` (checking `activeBuildProfile`, `'release'`, and `'debug'`) or staged binaries under `build/.cache/stage/<profile>/bin/<package>.slxb` before invoking `solix info`, and removes the temporary directory in a `finally` block.

Finally, `solix.restartServer` restarts `languageClient` if `languageClient.isRunning()` is true (otherwise calling `languageClient.start()`), and `solix.showReferences` bridges LSP CodeLens reference counts to VS Code's peek UI by executing `vscode.executeReferenceProvider` followed by `editor.action.showReferences`.

---

## References

### Uses / Redirects To
- [VS Code Index](spec--toolchain--services--vscode--README) — Parent index for all VS Code extension specifications.
- [Workspace Manifest & Profile Discovery (`manifest.ts`)](spec--toolchain--services--vscode--manifest_discovery) — Provides project root discovery, profile parsing, and artifact path resolution used by commands.
- [DAP Debug Adapter Client (`debug.ts`)](spec--toolchain--services--vscode--debug_client) — Handles debug sessions launched by `solix.debugMain` and `solix.debugTest`.
- [`solix build`](spec--toolchain--commands--build) — Documents the build and dependency-sync CLI pipeline invoked by `solix.buildProject` and `solix.syncPackages`.
- [`solix run`](spec--toolchain--commands--run) — Documents the execution and `--test` CLI flags invoked by `solix.runMain` and `solix.runTest`.
- [`solix info`](spec--toolchain--commands--info) — Documents the `--disasm` and `--api` inspection flags invoked by `VirtualContentProvider`.

### Used By / Referenced From
- [VS Code Index](spec--toolchain--services--vscode--README) — Indexes `commands.ts` as the interactive commands specification.
- [VS Code Extension Entrypoint (`extension.ts`)](spec--toolchain--services--vscode--extension) — Calls `registerSolixCommands` during extension activation.
