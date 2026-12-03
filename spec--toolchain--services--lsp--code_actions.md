> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/lsp/code_actions.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Quick-Fix Code Actions (`code_actions.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-lsp/src/code_actions.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Proposes quick fixes such as adding missing `import` declarations or correcting `::` vs `.` access diagnostics.

## LSP Contract
* Proposes quick fixes such as adding missing `import` declarations or correcting `::` vs `.` access diagnostics.

---

## References

### Uses / Redirects To
- [LSP Index](spec--toolchain--services--lsp--README) — Parent LSP capability index.
- [Binder Index](spec--compilation--pipeline--binder--README) — Semantic metadata provider.

### Used By / Referenced From
- [LSP Index](spec--toolchain--services--lsp--README) — Parent LSP index.
