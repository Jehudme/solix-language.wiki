> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/project_config/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Project Configuration Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies `manifest.yaml` syntax, build profiles, target kinds, optimization preset derivations, transitive dependency visibility, and manifest validation diagnostics.

## Specifications

| Spec | Scope |
| :--- | :--- |
| [Manifest Schema](spec--compilation--project_config--manifest_schema) | Top-level YAML 1.2 structure, `configuration:`, `vars:`, `profiles:`, & hooks |
| [Build Profiles](spec--compilation--project_config--profiles) | Self-contained `release`, `debug`, `test`, & custom profiles |
| [Target Kinds](spec--compilation--project_config--target_kinds) | `executable` vs `library` derivation defaults |
| [Optimization Presets](spec--compilation--project_config--optimization_presets) | `optimization_level 0..=3` derivation matrix |
| [Visibility Rules](spec--compilation--project_config--visibility_rules) | `private` vs `public` transitive export boundaries (`E0327`, `E0328`) |
| [Manifest Errors](spec--compilation--project_config--manifest_errors) | `E0401`–`E0405` validation diagnostics |

---

## References

### Uses / Redirects To
- [Project Manifest Schema (`manifest.yaml`)](spec--compilation--project_config--manifest_schema) — Defines the canonical YAML 1.2 structure parsed into `ProjectManifest` (`configuration:`, `profiles:`, `native_library_checksums:`, `natives:`, hooks, and package metadata).
- [Self-Contained Build Profiles](spec--compilation--project_config--profiles) — Specifies how named profiles (`release`, `debug`, `test`, or custom profiles) configure independent sources, dependencies, native targets, hooks, and optimization flags without inheritance.
- [Compilation Target Kinds (`executable` vs `library`)](spec--compilation--project_config--target_kinds) — Controls whether compilation preserves full exported API metadata (`library`) or prunes unreachable declarations (`executable`) via `TargetKind`.
- [Optimization Level Presets (`0..=3`)](spec--compilation--project_config--optimization_presets) — Maps `optimization_level` (`0..=3`) onto deterministic compiler & runtime defaults inside `ResolvedProfile::apply_optimization_defaults`.
- [Dependency Transitive Visibility (`private` vs `public`)](spec--compilation--project_config--visibility_rules) — Governs whether a package's dependencies become importable by downstream consumers and prevents private-type leakage in exported signatures (`E0327`, `E0328`).
- [Manifest Errors](spec--compilation--project_config--manifest_errors) — `E0401`–`E0405` validation diagnostics.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain.
- [Package Statement](spec--language--statements--declarations--package) — Root package ownership contract.
- [Import Statement](spec--language--statements--declarations--import) — Import visibility enforcement.
- [Toolchain Build Command](spec--toolchain--commands--build) — Reads `manifest.yaml`.
- [Toolchain Init Command](spec--toolchain--commands--init) — Generates starter `manifest.yaml`.
- [LSP Workspace](spec--toolchain--services--lsp--workspace) — Loads workspace manifest.
- [DAP Launch](spec--toolchain--services--dap--launch) — Resolves launch profiles.
