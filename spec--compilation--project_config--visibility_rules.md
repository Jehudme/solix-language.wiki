> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/project_config/visibility_rules.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dependency Transitive Visibility (`private` vs `public`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Governs whether a package's dependencies become importable by downstream consumers and prevents private-type leakage in exported signatures (`E0327`, `E0328`).

* **`private` (default):** Available exclusively to modules compiled within the declaring package (`visible_packages` excludes downstream dependents); exporting a type from a `private` dependency triggers `E0327`/`E0328`.
* **`public`:** Re-exported transitively so downstream packages importing this library can import and type-check public types from the upstream dependency (`solix add pkg --visibility public`).

---

## References

### Uses / Redirects To
- [Project Config Index](spec--compilation--project_config--README) — Parent configuration group.
- [Manifest Errors](spec--compilation--project_config--manifest_errors) — `E0401`–`E0405` failure diagnostics.
- [Compilation Options](spec--compilation--inputs--compilation_options) — Programmatic compiler inputs mapped from profiles.
- [Project Builder](spec--compilation--bundling--project_builder) — Consumes resolved profiles during `solix build`.

### Used By / Referenced From
- [Project Config Index](spec--compilation--project_config--README) — Parent configuration group.
- [Toolchain Add Command](spec--toolchain--commands--add) — Edits `manifest.yaml` dependencies.
- [Toolchain Check Command](spec--toolchain--commands--check) — Validates manifest profiles.
- [Toolchain Compile Command](spec--toolchain--commands--compile) — Resolves compile profiles.
- [Toolchain Build Command](spec--toolchain--commands--build) — Drives packaged profile builds.
