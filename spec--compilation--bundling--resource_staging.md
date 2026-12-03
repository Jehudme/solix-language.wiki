> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/bundling/resource_staging.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Packaged Resources & `res://` URI Model

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-common/src/project.rs, libraries/solixlib/src/io/Resource.slx` |
| **Last Verified** | `2026-12-03` |

## Summary
Copies project `resources/` into `.slxp`, enforcing Zip-Slip traversal protection and serving runtime `res://` lookups inside extracted bundles with local filesystem fallback.

## Packaging Contract
* Copies project `resources/` into `.slxp`, enforcing Zip-Slip traversal protection and serving runtime `res://` lookups inside extracted bundles with local filesystem fallback.

---

## References

### Uses / Redirects To
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Project build directives.
- [Solixlib Resource API](spec--solixlib--io--resource) — Runtime `res://` reader.

### Used By / Referenced From
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
