> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/store/package_cache.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Extracted Archive & Native Build Caches

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-common/src/cache.rs, crates/solix-toolchain/src/cache.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Maintains `InMemoryPackageCache`, `FilesystemPackageCache`, and `NoopPackageCache` keyed by SHA-256 content digests (`~/.solix/cache/`), avoiding repeated ZIP extraction and recompilation.

## Store Contract
* Maintains `InMemoryPackageCache`, `FilesystemPackageCache`, and `NoopPackageCache` keyed by SHA-256 content digests (`~/.solix/cache/`), avoiding repeated ZIP extraction and recompilation.

---

## References

### Uses / Redirects To
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Digest enforcement rules.

### Used By / Referenced From
- [Package Store Index](spec--toolchain--store--README) — Parent store group.
