> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/diagnostics/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compiler Diagnostics Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/diagnostics/`](../../../../../crates/solix-compilation/src/diagnostics/), [`crates/solix-common/src/diagnostics/`](../../../../../crates/solix-common/src/diagnostics/) |
| **Last Verified** | `2026-12-03` |

## Summary
Master catalog of all compiler diagnostics (`E0000`–`E0328`, `E9001`) plus cross-links to manifest (`E0401`–`E0405`), stdlib (`E0330`–`E0334`), cycle-config (`E0341`), and runtime (`R0000`–`R0027`) errors.

## Diagnostic Categories

| Code Range | Subsystem | Specification |
| :--- | :--- | :--- |
| **`E0000`, `E0011`–`E0018`** | Lexer | [Lexer Errors](spec--compilation--diagnostics--lexer_errors) |
| **`E0101`–`E0200`** | Parser | [Parser Errors](spec--compilation--diagnostics--parser_errors) |
| **`E0201`–`E0300`, `E0315`–`E0328`** | Semantic Binder | [Binder Errors](spec--compilation--diagnostics--binder_errors) |
| **`E0301`–`E0314`, `E9001`** | Bytecode Emission & Custom Phases | [Emission Errors](spec--compilation--diagnostics--emission_errors) |
| **`E0401`–`E0405`** | Manifest YAML Schema | [Manifest Errors](spec--compilation--project_config--manifest_errors) |
| **`E0330`–`E0334`** | Solixlib Standard Library | [Stdlib Errors](spec--solixlib--errors--stdlib_errors) |
| **`E0341`, `R0000`–`R0027`** | Runtime VM Traps & Cycle Collector | [Runtime Errors Index](spec--runtime--errors--README) |

---

## References

### Uses / Redirects To
- [Diagnostic Format](spec--compilation--diagnostics--diagnostic_format) — Shared `miette` & Display formatting contract.
- [Lexer Errors](spec--compilation--diagnostics--lexer_errors) — `E0000`–`E0018`.
- [Parser Errors](spec--compilation--diagnostics--parser_errors) — `E0101`–`E0200`.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — `E0201`–`E0328`.
- [Emission Errors](spec--compilation--diagnostics--emission_errors) — `E0301`–`E0314`, `E9001`.
- [Manifest Errors](spec--compilation--project_config--manifest_errors) — `E0401`–`E0405`.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0000`–`R0027`.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain.
- [LSP Diagnostics](spec--toolchain--services--lsp--diagnostics) — Maps error codes to documentation anchors.
