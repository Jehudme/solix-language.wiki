> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/project_config/manifest_errors.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Manifest Validation Errors (`E0401`–`E0405`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/diagnostics/manifest.rs`](../../../../../crates/solix-common/src/diagnostics/manifest.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative catalog of all YAML 1.2 `manifest.yaml` parsing and validation errors emitted by `solix-common`.

| Code | Rust Variant | Message Template | Remediation |
| :--- | :--- | :--- | :--- |
| **`E0401`** | `ParseFailed` | Failed to parse {filename}: {message}\n{snippet} | Ensure the manifest follows the valid Solix manifest.yaml schema. |
| **`E0402`** | `DeprecatedInherits` | DeprecatedInherits | Inspect compiler/manifest diagnostics. |
| **`E0403`** | `MissingReleaseProfile` | MissingReleaseProfile | Inspect compiler/manifest diagnostics. |
| **`E0404`** | `UnknownRootField` | UnknownRootField | Inspect compiler/manifest diagnostics. |
| **`E0405`** | `IoError` | Failed to read manifest file '{path}': {reason} | Check that the manifest file exists and has read permissions. |

---

## References

### Uses / Redirects To
- [Project Config Index](spec--compilation--project_config--README) — Parent manifest configuration group.
- [Diagnostics Index](spec--compilation--diagnostics--README) — Overall compiler & manifest diagnostics.

### Used By / Referenced From
- [Project Config Index](spec--compilation--project_config--README) — Manifest configuration rules.
- [Diagnostics Index](spec--compilation--diagnostics--README) — Registered error range.
- [LSP Diagnostics](spec--toolchain--services--lsp--diagnostics) — IDE error URLs.
