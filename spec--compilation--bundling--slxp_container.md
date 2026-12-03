> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/bundling/slxp_container.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `.slxp` Package Container Format

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-common/src/project.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Standard ZIP archive bundling root `binaries.slxb`, pruned active-profile `manifest.yaml`, platform-indexed native shared libraries under `bin/<target_triple>/`, and `resources/`.

## Packaging Contract
* Standard ZIP archive bundling root `binaries.slxb`, pruned active-profile `manifest.yaml`, platform-indexed native shared libraries under `bin/<target_triple>/`, and `resources/`.

---

## References

### Uses / Redirects To
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Project build directives.
- [Runtime FFI Native Loader](spec--runtime--ffi--native_loader) — Runtime library loading.

### Used By / Referenced From
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
