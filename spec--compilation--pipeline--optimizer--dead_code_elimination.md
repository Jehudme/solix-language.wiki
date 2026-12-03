> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/optimizer/dead_code_elimination.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# AST & Bytecode Dead Code Elimination (`ast_dce.rs`, `reachability.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/emitter/ast_dce.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Prunes unreferenced classes, static globals, methods, and unreachable functions when compiling `executable` targets (`strip_dead_code = true`) while preserving import aliases and entrypoint roots.

## Pass Contract
* Prunes unreferenced classes, static globals, methods, and unreachable functions when compiling `executable` targets (`strip_dead_code = true`) while preserving import aliases and entrypoint roots.

---

## References

### Uses / Redirects To
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
- [Optimization Presets](spec--compilation--project_config--optimization_presets) — Preset thresholds.

### Used By / Referenced From
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
