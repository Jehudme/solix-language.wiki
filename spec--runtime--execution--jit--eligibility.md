> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/jit/eligibility.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# JIT Compilation Eligibility & Modes

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/vm/jit/mod.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Documents target-gating (`x86_64`/`aarch64` non-Wasm under `jit` feature), function eligibility (`<= 4` parameters, no exception handlers, unambiguous `VarTable` register types), and `JitMode::{Off, Tiered, Eager}` policies (`Tiered` compiles loop functions on first call and non-loop functions after 50 calls).

## JIT Contract
* Documents target-gating (`x86_64`/`aarch64` non-Wasm under `jit` feature), function eligibility (`<= 4` parameters, no exception handlers, unambiguous `VarTable` register types), and `JitMode::{Off, Tiered, Eager}` policies (`Tiered` compiles loop functions on first call and non-loop functions after 50 calls).

---

## References

### Uses / Redirects To
- [JIT Index](spec--runtime--execution--jit--README) — Parent JIT group.
- [Interpreter Dispatch](spec--runtime--execution--interpreter) — Fallback & interop execution.

### Used By / Referenced From
- [JIT Index](spec--runtime--execution--jit--README) — Parent JIT group.
