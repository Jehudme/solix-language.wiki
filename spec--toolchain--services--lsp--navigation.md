> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/lsp/navigation.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Go-To Definition & References (`navigation.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-lsp/src/navigation.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Resolves cross-file and library-header (`SLXAST01`) definitions and all reference spans via `resolved_symbols`.

## LSP Contract
* Resolves cross-file and library-header (`SLXAST01`) definitions and all reference spans via `resolved_symbols`.

---

## References

### Uses / Redirects To
- [LSP Index](spec--toolchain--services--lsp--README) — Parent LSP capability index.
- [Binder Index](spec--compilation--pipeline--binder--README) — Semantic metadata provider.

### Used By / Referenced From
- [LSP Index](spec--toolchain--services--lsp--README) — Parent LSP index.
