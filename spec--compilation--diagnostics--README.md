> **Documentation Snapshot:** Published for **Solix v3.5.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.5.0/docs/spec/compilation/diagnostics/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compiler Diagnostics Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/diagnostics/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-compilation/src/diagnostics), [`crates/solix-common/src/diagnostics/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-common/src/diagnostics) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix compiler diagnostic subsystem provides a unified, source-mapped error reporting architecture spanning every phase of compilation from lexical scanning through bytecode emission and custom pipeline plugins. Rather than allowing individual compiler passes to emit unstructured strings or raw debug representations, every stage constructs a strongly typed `thiserror::Error` and `miette::Diagnostic` enum variant—`LexingError`, `ParsingError`, `BindingError`, or `EmissionError`—wrapped uniformly inside [`CompilationDiagnostic`](spec--compilation--diagnostics--diagnostic_format). Each diagnostic carries a standardized machine-readable error code (`E0000`–`E0328`, `E9001`), a `solix::*` diagnostic identifier, a labeled `SourceSpan` anchored to a specific `source_id`, and an actionable remediation hint.

Because the compilation pipeline is modular and supports both standard builds and editor-driven modes such as [LSP Diagnostics](spec--toolchain--services--lsp--diagnostics), diagnostics are accumulated as structured values inside `CompilationContext` rather than printed directly to standard error. Each `CompilationPhase` inspects failures through its `on_failure` lifecycle hook and returns `PhaseDecision::Continue` or `PhaseDecision::Halt`, allowing non-fatal phases to collect multiple diagnostics in a single pass while halting compilation before downstream stages operate on invalid artifacts.

> [!NOTE]
> Manifest validation errors (`E0401`–`E0405`) are defined in `solix-common` and wrapped transparently by `EmissionError::Manifest`, while standard library (`E0330`–`E0334`) and runtime VM trap (`R0000`–`R0027`) diagnostics live in their respective domain specifications.

## Diagnostic Categories

| Code Range | Subsystem | Specification |
| :--- | :--- | :--- |
| **`CompilationDiagnostic`** | Unified Wrapper & Display Hygiene | [Diagnostic Format](spec--compilation--diagnostics--diagnostic_format) |
| **`E0000`, `E0011`–`E0018`** | Lexer (`LexingError`) | [Lexer Errors](spec--compilation--diagnostics--lexer_errors) |
| **`E0101`–`E0200`** | Parser (`ParsingError`) | [Parser Errors](spec--compilation--diagnostics--parser_errors) |
| **`E0201`–`E0300`, `E0315`–`E0328`** | Semantic Binder (`BindingError`) | [Binder Errors](spec--compilation--diagnostics--binder_errors) |
| **`E0301`–`E0314`, `E9001`** | Bytecode Emission & Custom Phases (`EmissionError`) | [Emission Errors](spec--compilation--diagnostics--emission_errors) |
| **`E0401`–`E0405`** | Manifest YAML Schema (`ManifestError`) | [Manifest Errors](spec--compilation--project_config--manifest_errors) |
| **`E0330`–`E0334`** | Solixlib Standard Library | [Stdlib Errors](spec--solixlib--errors--stdlib_errors) |
| **`E0341`, `R0000`–`R0027`** | Runtime VM Traps & Cycle Collector | [Runtime Errors Index](spec--runtime--errors--README) |

---

## References

### Uses / Redirects To
- [Diagnostic Format](spec--compilation--diagnostics--diagnostic_format) — Defines the `CompilationDiagnostic` and `LocatedDiagnostic` wrappers, `miette` span mapping, and user-facing `Display` hygiene rules.
- [Lexer Errors](spec--compilation--diagnostics--lexer_errors) — Documents all `LexingError` codes (`E0000`, `E0011`–`E0018`) emitted during lexical tokenization.
- [Parser Errors](spec--compilation--diagnostics--parser_errors) — Documents all `ParsingError` codes (`E0101`–`E0200`) emitted during AST construction and literal validation.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Documents all `BindingError` codes (`E0201`–`E0300`, `E0315`–`E0328`) emitted during semantic analysis, type checking, and dependency verification.
- [Emission Errors](spec--compilation--diagnostics--emission_errors) — Documents all `EmissionError` codes (`E0301`–`E0314`) and the custom phase halt code (`E9001`).
- [Manifest Errors](spec--compilation--project_config--manifest_errors) — Documents `ManifestError` codes (`E0401`–`E0405`) for `manifest.yaml` parsing and schema validation.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Documents VM runtime trap codes (`R0000`–`R0027`) raised during bytecode execution.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Integrates compiler diagnostics into the overall compilation pipeline architecture.
- [LSP Diagnostics](spec--toolchain--services--lsp--diagnostics) — Maps standardized `E0xxx` error codes to IDE diagnostic entries and documentation links.
