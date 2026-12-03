> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/loader/dependency_verification.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Load-Time Dependency & Native Verification

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/context.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Validates external `<pkg>#<sha256_16>` binary hashes and host native library SHA-256 digests against `native_library_checksums` (`R0023`, `R0025`). `--no-verify` (`verify_checksums = false`) registers unhashed aliases for debugging.

## Loader Contract
* Validates external `<pkg>#<sha256_16>` binary hashes and host native library SHA-256 digests against `native_library_checksums` (`R0023`, `R0025`). `--no-verify` (`verify_checksums = false`) registers unhashed aliases for debugging.

---

## References

### Uses / Redirects To
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0008`, `R0013`, `R0020`, `R0023`–`R0025`.
- [Checksum Verification](spec--compilation--dependency_system--checksum_verification) — Compile-time hash publisher.

### Used By / Referenced From
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
