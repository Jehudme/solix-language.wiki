> **Documentation Snapshot:** Published for **Solix v3.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/spec/toolchain/services/lsp/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Language Server Protocol (`solix-lsp`) Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-lsp/src/`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix-lsp` crate implements Solix's Language Server Protocol 3.17 backend on top of `tower-lsp`, providing real-time IDE intelligence for single-file scripts and multi-file `manifest.yaml` projects. Built with `#![forbid(unsafe_code)]`, the server maintains live in-memory document overlays and debounced compilation snapshots so editors receive up-to-date diagnostics, type-aware completions, hover metadata, and structural navigation even while the user is actively typing incomplete code.

At the core of the server's responsiveness is a split between immediate lexical overlays and resilient semantic caching. In [LSP Server Protocol & Lifecycle](spec--toolchain--services--lsp--protocol), incoming `didOpen`, `didChange`, and `didSave` notifications synchronize editor buffers and schedule debounced background compilation on blocking worker threads, while [Workspace & Manifest Resolution](spec--toolchain--services--lsp--workspace) drives the compiler's lexing, resilient parsing, dependency resolution, and semantic binding passes. Whenever a syntax error prevents a clean re-bind, the workspace manager retains the last-known-good `BoundSemanticSnapshot` so interactive queries like [Type & Documentation Hover](spec--toolchain--services--lsp--hover) and [Context-Aware Auto-Completion](spec--toolchain--services--lsp--completion) continue operating seamlessly.

> [!IMPORTANT]
> `solix-lsp` configures `CompilationOptions` with `implicit_link_dependency_binaries = false` during workspace analysis so that missing `import` declarations surface the exact same binding errors in the editor as during `solix build`. See [Workspace & Manifest Resolution](spec--toolchain--services--lsp--workspace) and the [Compilation Pipeline](spec--compilation--pipeline--README) for the underlying semantic analysis contract.

## Core Protocol, Workspace & Intelligence Capabilities

The capabilities below form the foundation of `solix-lsp`—handling JSON-RPC lifecycle negotiation, multi-file workspace state, diagnostic translation, type-driven code intelligence, and symbol navigation.

| Capability | Source Module | Primary JSON-RPC Methods | Specification |
| :--- | :--- | :--- | :--- |
| **Protocol & Lifecycle** | [`server.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/server.rs) | `initialize`, `initialized`, `shutdown`, `textDocument/didOpen`, `textDocument/didChange`, `textDocument/didSave`, `textDocument/didClose`, `workspace/didChangeWatchedFiles` | [protocol.md](spec--toolchain--services--lsp--protocol) |
| **Workspace & Manifest** | [`workspace.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/workspace.rs) | Internal state (`WorkspaceManager`, `AnalysisSnapshot`, `BoundSemanticSnapshot`) | [workspace.md](spec--toolchain--services--lsp--workspace) |
| **Diagnostics & Doc Anchors** | [`diagnostics.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/diagnostics.rs) | `textDocument/publishDiagnostics` (push) | [diagnostics.md](spec--toolchain--services--lsp--diagnostics) |
| **Context-Aware Completion** | [`completion.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/completion.rs) | `textDocument/completion`, `completionItem/resolve` | [completion.md](spec--toolchain--services--lsp--completion) |
| **Type & Layout Hover** | [`hover.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/hover.rs) | `textDocument/hover` | [hover.md](spec--toolchain--services--lsp--hover) |
| **Signature Help** | [`signature_help.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/signature_help.rs) | `textDocument/signatureHelp` | [signature_help.md](spec--toolchain--services--lsp--signature_help) |
| **Navigation & Links** | [`navigation.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/navigation.rs) | `textDocument/definition`, `textDocument/typeDefinition`, `textDocument/implementation`, `textDocument/references`, `textDocument/documentHighlight`, `textDocument/documentLink` | [navigation.md](spec--toolchain--services--lsp--navigation) |
| **Document & Workspace Symbols** | [`symbols.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/symbols.rs) | `textDocument/documentSymbol`, `workspace/symbol` | [symbols.md](spec--toolchain--services--lsp--symbols) |
| **Semantic Tokens** | [`semantic_tokens.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/semantic_tokens.rs) | `textDocument/semanticTokens/full`, `textDocument/semanticTokens/range` | [semantic_tokens.md](spec--toolchain--services--lsp--semantic_tokens) |

## Refactoring, Structural & Formatting Capabilities

In addition to core analysis and navigation, `solix-lsp` exposes editor productivity features for inline hints, automated quick fixes, executable CodeLens triggers, safe workspace renaming, hierarchical browsing, and canonical formatting.

| Capability | Source Module | Primary JSON-RPC Methods | Specification |
| :--- | :--- | :--- | :--- |
| **Inlay Hints** | [`inlay_hints.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/inlay_hints.rs) | `textDocument/inlayHint` | [inlay_hints.md](spec--toolchain--services--lsp--inlay_hints) |
| **Code Actions** | [`code_actions.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/code_actions.rs) | `textDocument/codeAction` | [code_actions.md](spec--toolchain--services--lsp--code_actions) |
| **CodeLens** | [`code_lens.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/code_lens.rs) | `textDocument/codeLens` | [code_lens.md](spec--toolchain--services--lsp--code_lens) |
| **Workspace Rename** | [`rename.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/rename.rs) | `textDocument/prepareRename`, `textDocument/rename` | [rename.md](spec--toolchain--services--lsp--rename) |
| **Call & Type Hierarchy** | [`hierarchy.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/hierarchy.rs) | `textDocument/prepareCallHierarchy`, `callHierarchy/incomingCalls`, `callHierarchy/outgoingCalls`, `textDocument/prepareTypeHierarchy`, `typeHierarchy/supertypes`, `typeHierarchy/subtypes` | [hierarchy.md](spec--toolchain--services--lsp--hierarchy) |
| **Folding Ranges** | [`folding.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/folding.rs) | `textDocument/foldingRange` | [folding.md](spec--toolchain--services--lsp--folding) |
| **Selection Ranges** | [`selection_range.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/selection_range.rs) | `textDocument/selectionRange` | [selection_range.md](spec--toolchain--services--lsp--selection_range) |
| **Formatting Integration** | [`formatter.rs`](https://github.com/Jehudme/solix-language/blob/v3.7.0/crates/solix-lsp/src/formatter.rs) | `textDocument/formatting`, `textDocument/rangeFormatting`, `textDocument/onTypeFormatting` | [formatter_integration.md](spec--toolchain--services--lsp--formatter_integration) |

---

## References

### Uses / Redirects To
- [LSP Server Protocol & Lifecycle](spec--toolchain--services--lsp--protocol) — Specifies `tower-lsp` initialization, `ServerCapabilities` negotiation, debounced document synchronization, and JSON-RPC request dispatch.
- [Workspace & Manifest Resolution](spec--toolchain--services--lsp--workspace) — Specifies `WorkspaceManager`, `manifest.yaml` discovery, dependency caching, and resilient `AnalysisSnapshot` retention.
- [Diagnostic Mapping & Doc Anchors](spec--toolchain--services--lsp--diagnostics) — Specifies UTF-16 position conversion, compiler diagnostic translation, dead-code/unused-symbol hints, and `CodeDescription` URL routing.
- [Context-Aware Auto-Completion](spec--toolchain--services--lsp--completion) — Specifies `.` instance/postfix completion, `::` scope completion, `import` path completion, and `completionItem/resolve`.
- [Type & Documentation Hover](spec--toolchain--services--lsp--hover) — Specifies signature formatting, ARC `sizeof`/field-offset metadata, and doc comment extraction for `textDocument/hover`.
- [Call Parameter Signature Help](spec--toolchain--services--lsp--signature_help) — Specifies AST and lexical fallback call detection for overload-aware `textDocument/signatureHelp`.
- [Go-To Definition & References](spec--toolchain--services--lsp--navigation) — Specifies definition chaining, type definition, implementation, references, document highlights, and `res://` document links.
- [Document & Workspace Symbols](spec--toolchain--services--lsp--symbols) — Specifies hierarchical `DocumentSymbol` outlines and `workspace/symbol` fuzzy search.
- [Semantic Syntax Highlighting](spec--toolchain--services--lsp--semantic_tokens) — Specifies the 17-type, 4-modifier semantic token legend and delta-encoded token emission.
- [Inline Type & Parameter Inlay Hints](spec--toolchain--services--lsp--inlay_hints) — Specifies viewport-bounded parameter and type inlay hints.
- [Quick-Fix Code Actions](spec--toolchain--services--lsp--code_actions) — Specifies diagnostic-driven quick fixes for imports and access delimiters.
- [Executable Main & Test CodeLens](spec--toolchain--services--lsp--code_lens) — Specifies `Run`, `Debug`, and `Run Test` CodeLens generation.
- [Workspace Symbol Rename](spec--toolchain--services--lsp--rename) — Specifies `prepareRename` validation and cross-file `WorkspaceEdit` generation.
- [Type & Call Hierarchy](spec--toolchain--services--lsp--hierarchy) — Specifies call graph and class/interface inheritance hierarchy resolution.
- [Code Folding Ranges](spec--toolchain--services--lsp--folding) — Specifies foldable AST and comment block ranges.
- [Smart AST Selection Ranges](spec--toolchain--services--lsp--selection_range) — Specifies nested AST parent expansion ranges.
- [LSP Formatting Integration](spec--toolchain--services--lsp--formatter_integration) — Specifies full-document, range, and on-type formatting parity with `solix fmt`.
- [Compilation Pipeline](spec--compilation--pipeline--README) — Documents the underlying lexing, resilient parsing, dependency resolution, and semantic binding passes invoked by `solix-lsp`.
- [Formatter Tool](spec--toolchain--tools--formatter) — Documents the canonical formatting engine shared with `solix fmt`.

### Used By / Referenced From
- [Services Index](spec--toolchain--services--README) — Parent editor intelligence services index grouping LSP, DAP, and VS Code specifications.
- [LSP Command](spec--toolchain--commands--lsp) — Documents the `solix lsp` CLI entrypoint that runs `run_stdio_server`.
- [VS Code Extension](spec--toolchain--services--vscode--extension) — Documents the primary LSP client that spawns and communicates with `solix-lsp`.
