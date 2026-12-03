> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/store/bundled_bootstrap.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# First-Run Bundled Standard Library Bootstrap

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/assets.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Automatically installs embedded bundled `solixlib` archives matching the running toolchain version into `~/.solix/packages/` on first CLI launch (or manually via `solix install --bundled --force`), upgrading stale versioned bundles automatically.

## Store Contract
* Automatically installs embedded bundled `solixlib` archives matching the running toolchain version into `~/.solix/packages/` on first CLI launch (or manually via `solix install --bundled --force`), upgrading stale versioned bundles automatically.

---

## References

### Uses / Redirects To
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Digest enforcement rules.

### Used By / Referenced From
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
