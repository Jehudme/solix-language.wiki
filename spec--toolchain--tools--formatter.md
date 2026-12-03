> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/tools/formatter.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Source Formatter Engine

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-lsp/src/formatter.rs, crates/solix-toolchain/src/commands/fmt.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Formats Solix `.slx` source files deterministically (4-space indentation, brace spacing, `::`/`.` preservation, import sorting) powering both `solix fmt` and LSP `textDocument/formatting`.

## Tool Contract
* Formats Solix `.slx` source files deterministically (4-space indentation, brace spacing, `::`/`.` preservation, import sorting) powering both `solix fmt` and LSP `textDocument/formatting`.

---

## References

### Uses / Redirects To
- [Tools Index](spec--toolchain--tools--README) — Parent tools group.

### Used By / Referenced From
- [Tools Index](spec--toolchain--tools--README) — Parent tools group.
