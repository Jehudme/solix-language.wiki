> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/project_config/profiles.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Self-Contained Build Profiles

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies how named profiles (`release`, `debug`, `test`, or custom profiles) configure independent sources, dependencies, native targets, hooks, and optimization flags without inheritance.

> [!NOTE]
> Every profile under `profiles.<name>` resolves independently via `ResolvedProfile`; legacy `inherits:` keys are rejected (`E0402`). Default `release` baseline targets `Main::main` with `kind: executable` and `optimization_level: 3`.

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
