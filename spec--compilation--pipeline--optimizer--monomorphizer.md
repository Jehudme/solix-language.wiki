> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/optimizer/monomorphizer.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Generic Blueprint Monomorphizer (`monomorphizer.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/binder/monomorphizer.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Instantiates specialized concrete classes and methods from generic templates (`<Type>`) on demand (`E0318` on arity mismatch).

## Pass Contract
* Instantiates specialized concrete classes and methods from generic templates (`<Type>`) on demand (`E0318` on arity mismatch).

---

## References

### Uses / Redirects To
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
- [Optimization Presets](spec--compilation--project_config--optimization_presets) — Preset thresholds.

### Used By / Referenced From
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
- [Generic Declaration](spec--language--statements--declarations--generic) — Monomorphized AST targets.
