> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/lsp/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Language Server Protocol (`solix-lsp`) Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-lsp/src/`](../../../../../../crates/solix-lsp/src/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies every JSON-RPC capability and IDE feature implemented by `solix-lsp`.

## Capabilities

- [LSP Server Protocol & Lifecycle (`server.rs`)](spec--toolchain--services--lsp--protocol) — Implements `tower-lsp` `LanguageServer` initialization, `ServerCapabilities` negotiation, incremental text document sync, and `Cargo`/store dependency loading.
- [Workspace & Manifest Resolution (`workspace.rs`)](spec--toolchain--services--lsp--workspace) — Discovers enclosing `manifest.yaml`, loads active profile sources & dependencies using `CompilationPipeline::lsp()` with `implicit_link_dependency_binaries = false` so explicit `import` errors match CLI compilation.
- [Context-Aware Auto-Completion (`completion.rs`)](spec--toolchain--services--lsp--completion) — Suggests scope-qualified (`::`) static members/enums, instance (`.`) members, importable packages, local symbols, and keywords.
- [Type & Documentation Hover (`hover.rs`)](spec--toolchain--services--lsp--hover) — Displays inferred `BindingArtifacts::node_types`, resolved signatures, doc comments, and primitive/generic types under cursor spans.
- [Call Parameter Signature Help (`signature_help.rs`)](spec--toolchain--services--lsp--signature_help) — Tracks active parameter index inside function, method, and constructor argument lists.
- [Inline Type & Parameter Inlay Hints (`inlay_hints.rs`)](spec--toolchain--services--lsp--inlay_hints) — Renders inferred lambda types and call-argument parameter labels within editor viewports.
- [Quick-Fix Code Actions (`code_actions.rs`)](spec--toolchain--services--lsp--code_actions) — Proposes quick fixes such as adding missing `import` declarations or correcting `::` vs `.` access diagnostics.
- [Executable Main & Test CodeLens (`code_lens.rs`)](spec--toolchain--services--lsp--code_lens) — Emits clickable `Run` / `Debug` / `Run Test` CodeLens actions above `Main::main` and `test_*` methods.
- [Diagnostic Mapping & Doc Anchors (`diagnostics.rs`)](spec--toolchain--services--lsp--diagnostics) — Translates `LexingError`, `ParsingError`, `BindingError`, and `ManifestError` into LSP `Diagnostic` ranges with clickable `CodeDescription` URLs pointing into `docs/spec/` error tables.
- [Go-To Definition & References (`navigation.rs`)](spec--toolchain--services--lsp--navigation) — Resolves cross-file and library-header (`SLXAST01`) definitions and all reference spans via `resolved_symbols`.
- [Workspace Symbol Rename (`rename.rs`)](spec--toolchain--services--lsp--rename) — Prepares and applies validated workspace edits when renaming local variables, methods, classes, and fields.
- [Semantic Syntax Highlighting (`semantic_tokens.rs`)](spec--toolchain--services--lsp--semantic_tokens) — Classifies types, interfaces, enums, statics, functions, parameters, and modifiers into LSP delta-encoded semantic tokens.
- [Document & Workspace Symbols (`symbols.rs`)](spec--toolchain--services--lsp--symbols) — Indexes outline hierarchies (`DocumentSymbol`) and workspace symbol search (`workspace/symbol`).
- [Type & Call Hierarchy (`hierarchy.rs`)](spec--toolchain--services--lsp--hierarchy) — Resolves superclass/interface supertypes/subtypes and incoming/outgoing call trees.
- [Code Folding Ranges (`folding.rs`)](spec--toolchain--services--lsp--folding) — Computes foldable regions for imports, classes, methods, blocks, and multi-line comments.
- [Smart AST Selection Ranges (`selection_range.rs`)](spec--toolchain--services--lsp--selection_range) — Computes nested AST parent expansion ranges for smart editor selection.
- [LSP Formatting Integration (`formatter.rs`)](spec--toolchain--services--lsp--formatter_integration) — Applies `solix-lsp` formatting rules on `textDocument/formatting` matching `solix fmt` byte-for-byte.

---

## References

### Uses / Redirects To
- [LSP Server Protocol & Lifecycle (`server.rs`)](spec--toolchain--services--lsp--protocol) — Implements `tower-lsp` `LanguageServer` initialization, `ServerCapabilities` negotiation, 
- [Workspace & Manifest Resolution (`workspace.rs`)](spec--toolchain--services--lsp--workspace) — Discovers enclosing `manifest.yaml`, loads active profile sources & dependencies using `Co
- [Context-Aware Auto-Completion (`completion.rs`)](spec--toolchain--services--lsp--completion) — Suggests scope-qualified (`::`) static members/enums, instance (`.`) members, importable p
- [Type & Documentation Hover (`hover.rs`)](spec--toolchain--services--lsp--hover) — Displays inferred `BindingArtifacts::node_types`, resolved signatures, doc comments, and p
- [Call Parameter Signature Help (`signature_help.rs`)](spec--toolchain--services--lsp--signature_help) — Tracks active parameter index inside function, method, and constructor argument lists.
- [Inline Type & Parameter Inlay Hints (`inlay_hints.rs`)](spec--toolchain--services--lsp--inlay_hints) — Renders inferred lambda types and call-argument parameter labels within editor viewports.
- [Quick-Fix Code Actions (`code_actions.rs`)](spec--toolchain--services--lsp--code_actions) — Proposes quick fixes such as adding missing `import` declarations or correcting `::` vs `.
- [Executable Main & Test CodeLens (`code_lens.rs`)](spec--toolchain--services--lsp--code_lens) — Emits clickable `Run` / `Debug` / `Run Test` CodeLens actions above `Main::main` and `test
- [Diagnostic Mapping & Doc Anchors (`diagnostics.rs`)](spec--toolchain--services--lsp--diagnostics) — Translates `LexingError`, `ParsingError`, `BindingError`, and `ManifestError` into LSP `Di
- [Go-To Definition & References (`navigation.rs`)](spec--toolchain--services--lsp--navigation) — Resolves cross-file and library-header (`SLXAST01`) definitions and all reference spans vi
- [Workspace Symbol Rename (`rename.rs`)](spec--toolchain--services--lsp--rename) — Prepares and applies validated workspace edits when renaming local variables, methods, cla
- [Semantic Syntax Highlighting (`semantic_tokens.rs`)](spec--toolchain--services--lsp--semantic_tokens) — Classifies types, interfaces, enums, statics, functions, parameters, and modifiers into LS
- [Document & Workspace Symbols (`symbols.rs`)](spec--toolchain--services--lsp--symbols) — Indexes outline hierarchies (`DocumentSymbol`) and workspace symbol search (`workspace/sym
- [Type & Call Hierarchy (`hierarchy.rs`)](spec--toolchain--services--lsp--hierarchy) — Resolves superclass/interface supertypes/subtypes and incoming/outgoing call trees.
- [Code Folding Ranges (`folding.rs`)](spec--toolchain--services--lsp--folding) — Computes foldable regions for imports, classes, methods, blocks, and multi-line comments.
- [Smart AST Selection Ranges (`selection_range.rs`)](spec--toolchain--services--lsp--selection_range) — Computes nested AST parent expansion ranges for smart editor selection.
- [LSP Formatting Integration (`formatter.rs`)](spec--toolchain--services--lsp--formatter_integration) — Applies `solix-lsp` formatting rules on `textDocument/formatting` matching `solix fmt` byt
- [Compilation Pipeline](spec--compilation--pipeline--README) — Shared semantic analysis engine.
- [Formatter Tool](spec--toolchain--tools--formatter) — Shared formatting implementation.

### Used By / Referenced From
- [Services Index](spec--toolchain--services--README) — Parent editor services group.
- [LSP Command](spec--toolchain--commands--lsp) — Launches server.
- [VS Code Extension](spec--toolchain--services--vscode--extension) — Primary LSP client.
