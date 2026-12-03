> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/lsp/diagnostics.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Diagnostic Mapping & Doc Anchors (`diagnostics.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-lsp/src/diagnostics.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Translates `LexingError`, `ParsingError`, `BindingError`, and `ManifestError` into LSP `Diagnostic` ranges with clickable `CodeDescription` URLs pointing into `docs/spec/` error tables.

## LSP Contract
* Translates `LexingError`, `ParsingError`, `BindingError`, and `ManifestError` into LSP `Diagnostic` ranges with clickable `CodeDescription` URLs pointing into `docs/spec/` error tables.

---

## References

### Uses / Redirects To
- [LSP Index](spec--toolchain--services--lsp--README) — Parent LSP capability index.
- [Binder Index](spec--compilation--pipeline--binder--README) — Semantic metadata provider.

### Used By / Referenced From
- [LSP Index](spec--toolchain--services--lsp--README) — Parent LSP index.
