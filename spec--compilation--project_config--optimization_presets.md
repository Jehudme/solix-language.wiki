> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/project_config/optimization_presets.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Optimization Level Presets (`0..=3`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/project.rs`](../../../../../crates/solix-common/src/project.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Maps `optimization_level` (`0..=3`) onto deterministic compiler & runtime defaults inside `ResolvedProfile::apply_optimization_defaults`.

| Level | `inline_threshold` | `debug_symbols` | `static` Linking | `emit_disassembly` | `jit_mode` | `bytecode_optimization` | `verify_checksum` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0`** | `0` | `true` | `false` | `true` | `off` | `false` | `false` |
| **`1`** | `4` | `true` | `false` | `false` | `tiered` | `true` | `false` |
| **`2`** | `8` | `false` | `true` | `false` | `tiered` | `true` | `false` (`!is_static`) |
| **`3`** | `16` | `false` | `true` | `false` | `tiered` | `true` | `false` (`!is_static`) |

> [!TIP]
> Individual fields inside a profile (`debug_symbols`, `jit_mode`, `verify_checksum`, `emit_disassembly`, `strip_dead_code`) explicitly override derived `optimization_level` presets.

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
