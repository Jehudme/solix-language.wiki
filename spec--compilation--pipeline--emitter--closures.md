> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/emitter/closures.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Closure & Lambda Lowering (`closures.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/emitter/closures.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Computes lambda free-variable captures, emits stateless `FnPtr` references for empty captures or `PackClosure` / `UnpackCaptures` environments for stateful closures.

## Emission Contract
* Computes lambda free-variable captures, emits stateless `FnPtr` references for empty captures or `PackClosure` / `UnpackCaptures` environments for stateful closures.

---

## References

### Uses / Redirects To
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Parent emitter group.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Serialized binary output.
- [Runtime VM ISA](spec--runtime--execution--isa) — Target VM instructions.

### Used By / Referenced From
- [Emitter Index](spec--compilation--pipeline--emitter--README) — Parent emitter group.
