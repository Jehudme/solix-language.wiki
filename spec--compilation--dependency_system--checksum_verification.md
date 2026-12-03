> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/dependency_system/checksum_verification.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Cryptographic SHA-256 Checksum Verification

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/hash.rs`](../../../../../crates/solix-common/src/hash.rs), [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Enforces single-pass SHA-256 integrity checks across dynamic `.slxb` dependencies and packaged native shared libraries under `native_library_checksums`.

> [!CAUTION]
> Passing `--no-verify` disables compile-time and load-time SHA-256 tampering checks and causes `RuntimeContext` to register unverified hash aliases. Use strictly for local development debugging.

## Verification Scope
* **Dynamic Bytecode Links:** Compiler embeds `sha256_prefix_16` from `BinaryProgram::compute_sha256()` into external symbols (`<pkg>#<sha256_16>`); `RuntimeContext` rejects tampered `.slxb` payloads.
* **Native Shared Libraries:** `manifest.yaml` `native_library_checksums:` binds `(target_triple, filename)` entries against host binary bytes before `SharedLibraryLoader` loads `.so`/`.dylib`/`.dll` artifacts.

---

## References

### Uses / Redirects To
- [Dependency System Index](spec--compilation--dependency_system--README) — Parent dependency group.
- [SLXB Symbols](spec--compilation--outputs--slxb_symbols) — 16-hex SHA-256 symbol identity prefixes.
- [Runtime Dependency Verification](spec--runtime--loader--dependency_verification) — Load-time validation peer.

### Used By / Referenced From
- [Dependency System Index](spec--compilation--dependency_system--README) — Parent group.
- [Runtime Dependency Verification](spec--runtime--loader--dependency_verification) — Verifies hashes embedded during compilation.
- [Toolchain Install Command](spec--toolchain--commands--install) — Validates package checksums during install.
