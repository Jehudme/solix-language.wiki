> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/inputs/compilation_options.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compilation Options (`CompilationOptions`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | ``crates/solix-compilation/src/CompilationContext.rs`` |
| **Last Verified** | `2026-12-03` |

## Summary
Defines compiler input configuration (`profile`, `codes`, `package_name`, `entry_point`, `link_mode`, `target_kind`, `jit_mode`, `verify_checksums`, `debug_symbols`, `strip_dead_code`, `emit_export_metadata`, `implicit_link_dependency_binaries`).

> [!NOTE]
> Defined with `#![forbid(unsafe_code)]` and deterministic value semantics so repeated builds remain reproducible across host OSes.

## Contract Details
* Defines compiler input configuration (`profile`, `codes`, `package_name`, `entry_point`, `link_mode`, `target_kind`, `jit_mode`, `verify_checksums`, `debug_symbols`, `strip_dead_code`, `emit_export_metadata`, `implicit_link_dependency_binaries`).

---

## References

### Uses / Redirects To
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Pipeline Index](spec--compilation--pipeline--README) — Pipeline stages consuming inputs.

### Used By / Referenced From
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Toolchain Check Command](spec--toolchain--commands--check) — Configures semantic-only inputs.
- [Toolchain Compile Command](spec--toolchain--commands--compile) — Configures bytecode emission inputs.
