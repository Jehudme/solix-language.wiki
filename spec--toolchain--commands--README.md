> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CLI Subcommands Reference Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Canonical index of all 19 `solix` subcommands matching `enum Commands` 1:1.

## Subcommand Registry (19 Commands)

| Command | Summary |
| :--- | :--- |
| [`solix new`](spec--toolchain--commands--new) | Project & Native Subproject Scaffolding |
| [`solix init`](spec--toolchain--commands--init) | Existing Directory Manifest Initialization |
| [`solix add`](spec--toolchain--commands--add) | Dependency Manifest Registration |
| [`solix check`](spec--toolchain--commands--check) | Semantic & Dependency Verification |
| [`solix compile`](spec--toolchain--commands--compile) | Bytecode Container Compilation (`.slxb`) |
| [`solix build`](spec--toolchain--commands--build) | Declarative Project & Native Packaging (`.slxp`) |
| [`solix run`](spec--toolchain--commands--run) | Virtual Machine & JIT Execution |
| [`solix test`](spec--toolchain--commands--test) | Project Test Suite Execution |
| [`solix clean`](spec--toolchain--commands--clean) | Build Artifact & Cache Cleanup |
| [`solix install`](spec--toolchain--commands--install) | Local Store, Bundled Stdlib & VS Code Installation |
| [`solix uninstall`](spec--toolchain--commands--uninstall) | Local Store Package & Binary Removal |
| [`solix export`](spec--toolchain--commands--export) | Package & Standalone Binary Export |
| [`solix list`](spec--toolchain--commands--list) | Local Store Inventory & Inspection |
| [`solix info`](spec--toolchain--commands--info) | Container, Disassembly & API Inspection |
| [`solix fmt`](spec--toolchain--commands--fmt) | Official Source Code Formatter |
| [`solix doc`](spec--toolchain--commands--doc) | API Documentation Generator |
| [`solix wiki`](spec--toolchain--commands--wiki) | Bundled Offline Documentation & Search Portal |
| [`solix lsp`](spec--toolchain--commands--lsp) | Language Server Protocol Daemon |
| [`solix dap`](spec--toolchain--commands--dap) | Debug Adapter Protocol Server |

---

## References

### Uses / Redirects To
- [`solix new`](spec--toolchain--commands--new) — Project & Native Subproject Scaffolding
- [`solix init`](spec--toolchain--commands--init) — Existing Directory Manifest Initialization
- [`solix add`](spec--toolchain--commands--add) — Dependency Manifest Registration
- [`solix check`](spec--toolchain--commands--check) — Semantic & Dependency Verification
- [`solix compile`](spec--toolchain--commands--compile) — Bytecode Container Compilation (`.slxb`)
- [`solix build`](spec--toolchain--commands--build) — Declarative Project & Native Packaging (`.slxp`)
- [`solix run`](spec--toolchain--commands--run) — Virtual Machine & JIT Execution
- [`solix test`](spec--toolchain--commands--test) — Project Test Suite Execution
- [`solix clean`](spec--toolchain--commands--clean) — Build Artifact & Cache Cleanup
- [`solix install`](spec--toolchain--commands--install) — Local Store, Bundled Stdlib & VS Code Installation
- [`solix uninstall`](spec--toolchain--commands--uninstall) — Local Store Package & Binary Removal
- [`solix export`](spec--toolchain--commands--export) — Package & Standalone Binary Export
- [`solix list`](spec--toolchain--commands--list) — Local Store Inventory & Inspection
- [`solix info`](spec--toolchain--commands--info) — Container, Disassembly & API Inspection
- [`solix fmt`](spec--toolchain--commands--fmt) — Official Source Code Formatter
- [`solix doc`](spec--toolchain--commands--doc) — API Documentation Generator
- [`solix wiki`](spec--toolchain--commands--wiki) — Bundled Offline Documentation & Search Portal
- [`solix lsp`](spec--toolchain--commands--lsp) — Language Server Protocol Daemon
- [`solix dap`](spec--toolchain--commands--dap) — Debug Adapter Protocol Server
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Command routing entrypoint.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain tree.
- [CLI Overview Guide](guide--02_cli_overview) — Beginner showcase linking here.
- [CLI Lifecycle Runner](spec--cicd--verification--cli_lifecycle_runner) — End-to-end CLI verification.
