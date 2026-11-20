> **Documentation Snapshot:** Published for **Solix v1.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.7.0/docs/wiki/errors/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Diagnostic Error Code Encyclopedia

This encyclopedia catalogs all diagnostic error codes emitted by the Solix compiler (`E0000`–`E0350`) and runtime execution faults (`R0001`–`R0024`).

Per [`GL-0012`](https://github.com/Jehudme/solix-language/blob/v1.7.0/docs/guidelines/authoring-features-and-wiki.md), each entry specifies the exact root cause, invariant violated, bad code example, and corrected code example.

---

## Diagnostic Categories

| Code Range | Subsystem | Description & Specification Link |
| :--- | :--- | :--- |
| [**`E0000` – `E0015`**](wiki--errors--lexer-errors) | **Lexical Analyzer** | Unterminated literals, invalid escapes, unexpected characters. |
| [**`E0101` – `E0200`**](wiki--errors--parser-errors) | **Recursive-Descent Parser** | Grammar syntax errors, mismatched delimiters, misplaced statements. |
| [**`E0201` – `E0290`**](wiki--errors--binder-errors) | **Semantic Type Binder** | Type mismatches, undefined symbols, static `::` vs `.`, VTable conflicts. |
| [**`E0300` – `E0350`**](wiki--errors--emission-errors) | **Bytecode Emitter** | Register overflow, corrupt container structure, pool limits. |
| [**`R0001` – `R0024`**](wiki--errors--runtime-errors) | **Virtual Machine Runtime** | Runtime traps, null dereferences, invalid casts, process exit codes. |
