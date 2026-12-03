> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/packaging/bootstrap.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Toolchain Store Auto-Bootstrap

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/assets.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Extracts the matching bundled `solixlib-<profile>@<version>.slxp` artifact into `~/.solix/packages/` on first CLI launch unless suppressed via `--no-std`.

## Contract
* Extracts the matching bundled `solixlib-<profile>@<version>.slxp` artifact into `~/.solix/packages/` on first CLI launch unless suppressed via `--no-std`.

---

## References

### Uses / Redirects To
- [Packaging Index](spec--solixlib--packaging--README) — Parent packaging group.

### Used By / Referenced From
- [Packaging Index](spec--solixlib--packaging--README) — Parent packaging group.
