> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/loader/static_initialization.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Topological `@init` Static Initialization

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/vm/engine.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Executes `@init` static field initializers strictly post-order (dependencies before callers across `secondary_programs`) exactly once during `VirtualMachine::new_initialized` (`statics_initialized = true`).

## Loader Contract
* Executes `@init` static field initializers strictly post-order (dependencies before callers across `secondary_programs`) exactly once during `VirtualMachine::new_initialized` (`statics_initialized = true`).

---

## References

### Uses / Redirects To
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0008`, `R0013`, `R0020`, `R0023`–`R0025`.

### Used By / Referenced From
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
