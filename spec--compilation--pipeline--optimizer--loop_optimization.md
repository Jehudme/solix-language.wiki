> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/optimizer/loop_optimization.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Loop Invariant Motion & Scalar Loop Specialization

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/optimizer/bytecode_optimizer.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Hoists loop-invariant computations, flattens binary additive self-recursion into accumulator loops, and validates integer unit-stride loop bounds.

## Pass Contract
* Hoists loop-invariant computations, flattens binary additive self-recursion into accumulator loops, and validates integer unit-stride loop bounds.

---

## References

### Uses / Redirects To
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
- [Optimization Presets](spec--compilation--project_config--optimization_presets) — Preset thresholds.

### Used By / Referenced From
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
