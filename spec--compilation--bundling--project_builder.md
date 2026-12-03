> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/bundling/project_builder.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Project Builder (`solix build` Phase 0–6 Orchestrator)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/build.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Executes isolated profile builds across Phases 0–6: pre-flight environment/Docker checks, `pre_compile` hooks, native Rust/C library compilation, Solix bytecode compilation, `post_compile` hooks, checksum hashing, and `.slxp` packaging.

## Packaging Contract
* Executes isolated profile builds across Phases 0–6: pre-flight environment/Docker checks, `pre_compile` hooks, native Rust/C library compilation, Solix bytecode compilation, `post_compile` hooks, checksum hashing, and `.slxp` packaging.

---

## References

### Uses / Redirects To
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Project build directives.

### Used By / Referenced From
- [Bundling Index](spec--compilation--bundling--README) — Parent bundling group.
