> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/project_config/manifest_schema.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Project Manifest Schema (`manifest.yaml`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines the canonical YAML 1.2 structure parsed into `ProjectManifest` (`configuration:`, `profiles:`, `native_library_checksums:`, `natives:`, hooks, and package metadata).

> [!IMPORTANT]
> Unknown root or profile keys trigger `E0404` (`#[serde(deny_unknown_fields)]`), while deprecated `inherits:` keys trigger `E0402` (`manifest.yaml` profiles are strictly self-contained).

## Top-Level Manifest Structure

```yaml
configuration:
  name: my_app
  version: "0.1.0"
  description: "Sample Solix project"
  license: "Apache-2.0"
  authors: ["Author Name"]

vars:
  opt_default: 3

profiles:
  release:
    kind: executable
    entrypoint: "Main::main"
    optimization_level: *opt_default
    sources: ["src"]
    pre_compile: []
    post_compile: []
    dependencies:
      solixlib: { version: "^3.3.0", profile: "release", visibility: "private" }
    natives: {}

native_library_checksums: {}
```

* **Required Sections Enforced:** `configuration:`, `profiles:` (must include `release` -> `E0403`), `dependencies`, `natives`, `pre_compile:`, `post_compile:`, and `native_library_checksums:`.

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
