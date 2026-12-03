> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/store/sha256_utils.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Store & Registry SHA-256 Utilities

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-common/src/hash.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Provides streaming SHA-256 hashing (`sha256_bytes`, `sha256_file`, `sha256_hex`) for verifying installed `.slxp` archives, native shared libraries, and cache freshness.

## Store Contract
* Provides streaming SHA-256 hashing (`sha256_bytes`, `sha256_file`, `sha256_hex`) for verifying installed `.slxp` archives, native shared libraries, and cache freshness.

---

## References

### Uses / Redirects To
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Digest enforcement rules.

### Used By / Referenced From
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
