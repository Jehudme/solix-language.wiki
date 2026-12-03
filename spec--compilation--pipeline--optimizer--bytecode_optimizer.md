> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/optimizer/bytecode_optimizer.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Bytecode Peephole Optimizer (`bytecode_optimizer.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/optimizer/bytecode_optimizer.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Executes constant folding, dead jump threading, register copy propagation, post-LICM `AddBandI32` fusion, and `MOD_MAGIC_TABLE` immediate modulo lowering.

## Pass Contract
* Executes constant folding, dead jump threading, register copy propagation, post-LICM `AddBandI32` fusion, and `MOD_MAGIC_TABLE` immediate modulo lowering.

---

## References

### Uses / Redirects To
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
- [Optimization Presets](spec--compilation--project_config--optimization_presets) — Preset thresholds.

### Used By / Referenced From
- [Optimizer Index](spec--compilation--pipeline--optimizer--README) — Parent optimizer group.
