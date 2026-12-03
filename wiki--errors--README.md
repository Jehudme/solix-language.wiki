> **Documentation Snapshot:** Published for **Solix v3.3.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.3.0/docs/wiki/errors/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Diagnostic Error Code Encyclopedia

This encyclopedia catalogs every diagnostic error code emitted by the Solix compiler (`E0000`–`E0405`, `E9001`), runtime traps (`R0000`–`R0027`), and bundled toolchain/stdlib diagnostics.

Per [`GL-0012`](https://github.com/Jehudme/solix-language/blob/v3.3.0/docs/guidelines/authoring-features-and-wiki.md), entries specify the invariant violated, cause, remediation hint, and examples synchronized directly with [`crates/solix-common/src/diagnostics/`](https://github.com/Jehudme/solix-language/blob/v3.3.0/crates/solix-common/src/diagnostics), [`crates/solix-compilation/src/diagnostics/`](https://github.com/Jehudme/solix-language/blob/v3.3.0/crates/solix-compilation/src/diagnostics), and [`crates/solix-runtime/src/exceptions/errors.rs`](https://github.com/Jehudme/solix-language/blob/v3.3.0/crates/solix-runtime/src/exceptions/errors.rs).

---

## Diagnostic Categories

| Code Range | Subsystem | Description & Specification Link |
| :--- | :--- | :--- |
| [**`E0000`, `E0011` – `E0018`**](wiki--errors--lexer-errors) | **Lexical Analyzer** | Unterminated literals, invalid number prefixes/underscores/exponents, unexpected characters, source limits. |
| [**`E0101` – `E0200`**](wiki--errors--parser-errors) | **Recursive-Descent Parser** | Grammar syntax errors, mismatched delimiters, misplaced statements. |
| [**`E0201` – `E0299`, `E0315` – `E0328`**](wiki--errors--binder-errors) | **Semantic Type Binder** | Type mismatches, undefined symbols, static `::` vs `.`, VTable/exception/switch checks, visibility/import validation. |
| [**`E0301` – `E0314`, `E0330` – `E0341`, `E0401` – `E0405`, `E9001`**](wiki--errors--emission-errors) | **Bytecode Emitter, Manifest & Toolchain** | Register/pool limits, binary container corruption, manifest schema errors, stdlib/CLI errors, custom plugins. |
| [**`R0000` – `R0027`**](wiki--errors--runtime-errors) | **Virtual Machine Runtime** | Runtime traps, null dereferences, invalid casts, process exit codes. |
