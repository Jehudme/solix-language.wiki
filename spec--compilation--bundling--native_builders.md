> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/bundling/native_builders.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Native Cargo (`solix-ffi`) & CMake (`solix::ffi`) Auto-Detection

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/build.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Detects `Cargo.toml` or `CMakeLists.txt` native subprojects under `natives/`, enforces `__native_<name>` shared-library naming, computes SHA-256 digests into `native_library_checksums`, and injects host build caches under `build/.cache/`.

## Packaging Contract
* Detects `Cargo.toml` or `CMakeLists.txt` native subprojects under `natives/`, enforces `__native_<name>` shared-library naming, computes SHA-256 digests into `native_library_checksums`, and injects host build caches under `build/.cache/`.

---

## References

### Uses / Redirects To
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Project build directives.
- [Runtime FFI Native Loader](spec--runtime--ffi--native_loader) — Runtime library loading.

### Used By / Referenced From
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
