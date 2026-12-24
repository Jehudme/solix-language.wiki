> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/compilation/project_config/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Project Configuration Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/project.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/project.rs), [`crates/solix-common/src/diagnostics/manifest.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-common/src/diagnostics/manifest.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The Project Configuration category defines how Solix discovers, parses, validates, and resolves project manifests into deterministic compiler settings before any source file is lexed or bound. Implemented in `solix-common`, this layer establishes the canonical `manifest.yaml` contract (`ProjectManifest`), enforces strict schema validation with `#[serde(deny_unknown_fields)]`, and translates high-level user preferences into an explicit `ResolvedProfile` consumed by `CompilationOptions` and `ProjectBuilder`.

Every build configuration in Solix is organized around self-contained named profiles (`release`, `debug`, `test`, or custom profile names) that resolve independently without cross-profile inheritance. Within each profile, [Target Kinds](spec--compilation--project_config--target_kinds) determine whether the compiler produces a pruned standalone `executable` or an API-preserving `library`, while [Optimization Presets](spec--compilation--project_config--optimization_presets) map `optimization_level` (`0..=3`) onto deterministic defaults for inlining, debug symbols, static linking, disassembly emission, JIT mode, and checksum verification (validating decoded `bin/*.slxb` binaries before native library checksum checks and caching extracted `.slxb` bytes verbatim via `LoadedSlxp::raw_binary_bytes` so `content_sha256` remains identical across cache miss and cache hit).

> [!IMPORTANT]
> Transitive dependency exposure is also governed at the manifest boundary: [Visibility Rules](spec--compilation--project_config--visibility_rules) isolate `private` dependencies from downstream consumers and prevent private types from leaking into public library signatures (`E0327`, `E0328`). Schema, syntax, and I/O failures during manifest loading are reported through [Manifest Errors](spec--compilation--project_config--manifest_errors) (`E0401`–`E0405`).

## Specifications

| Spec | Scope |
| :--- | :--- |
| [Manifest Schema](spec--compilation--project_config--manifest_schema) | Top-level YAML 1.2 structure, `configuration:`, `vars:`, `profiles:`, `natives:`, `native_library_checksums:`, and hooks |
| [Build Profiles](spec--compilation--project_config--profiles) | Self-contained `release`, `debug`, `test`, and custom profiles via `ResolvedProfile` |
| [Target Kinds](spec--compilation--project_config--target_kinds) | `executable` vs `library` derivation defaults for `embed_ast` and `strip_dead_code` |
| [Optimization Presets](spec--compilation--project_config--optimization_presets) | `optimization_level` (`0..=3`) derivation matrix and explicit profile overrides |
| [Visibility Rules](spec--compilation--project_config--visibility_rules) | `private` vs `public` transitive export boundaries and leak prevention (`E0327`, `E0328`) |
| [Manifest Errors](spec--compilation--project_config--manifest_errors) | `E0401`–`E0405` `ManifestError` variants, breadcrumb enrichment, and remediation |

---

## References

### Uses / Redirects To
- [Project Manifest Schema (`manifest.yaml`)](spec--compilation--project_config--manifest_schema) — Defines the canonical YAML 1.2 structure parsed into `ProjectManifest` (`configuration:`, `profiles:`, `native_library_checksums:`, `natives:`, hooks, and package metadata).
- [Self-Contained Build Profiles](spec--compilation--project_config--profiles) — Specifies how named profiles (`release`, `debug`, `test`, or custom profiles) configure independent sources, dependencies, native targets, hooks, and optimization flags without inheritance.
- [Compilation Target Kinds (`executable` vs `library`)](spec--compilation--project_config--target_kinds) — Controls whether compilation preserves full exported API metadata (`library`) or prunes unreachable declarations (`executable`) via `TargetKind`.
- [Optimization Level Presets (`0..=3`)](spec--compilation--project_config--optimization_presets) — Maps `optimization_level` (`0..=3`) onto deterministic compiler and runtime defaults inside `ResolvedProfile::apply_optimization_defaults`.
- [Dependency Transitive Visibility (`private` vs `public`)](spec--compilation--project_config--visibility_rules) — Governs whether a package's dependencies become importable by downstream consumers and prevents private-type leakage in exported signatures (`E0327`, `E0328`).
- [Manifest Validation Errors (`E0401`–`E0405`)](spec--compilation--project_config--manifest_errors) — Documents all `ManifestError` variants, YAML breadcrumb path extraction, and `miette` source snippet rendering.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain indexing project configuration as the entry specification group.
- [Package Statement](spec--language--statements--declarations--package) — References project manifest configuration for root package ownership validation.
- [Import Statement](spec--language--statements--declarations--import) — Relies on manifest dependency visibility rules to enforce import accessibility.
- [Toolchain Build Command](spec--toolchain--commands--build) — Reads `manifest.yaml` and resolves the target profile to orchestrate `.slxp` builds.
- [Toolchain Init Command](spec--toolchain--commands--init) — Scaffolds a starter `manifest.yaml` conforming to this schema.
- [LSP Workspace](spec--toolchain--services--lsp--workspace) — Loads workspace `manifest.yaml` profiles to configure background diagnostics and dependency resolution.
- [DAP Launch](spec--toolchain--services--dap--launch) — Resolves launch profiles and entrypoints from `manifest.yaml` when starting debug sessions.
