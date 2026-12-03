> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/jit/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Cranelift JIT Engine Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/vm/jit/`](../../../../../../crates/solix-runtime/src/vm/jit/) |
| **Last Verified** | `2026-12-03` |

## Summary
Optional Cranelift `0.138` native JIT engine compiling hot eligible Solix bytecode functions on `x86_64` and `aarch64`.

## JIT Subsystems

| Spec | Focus |
| :--- | :--- |
| [Eligibility & Modes](spec--runtime--execution--jit--eligibility) | `JitMode` policies & per-function eligibility checks |
| [Cranelift Codegen](spec--runtime--execution--jit--codegen) | Cranelift `0.138` lowering, tail-recursion & inline ARC fast paths |
| [Slow-Path Bridge](spec--runtime--execution--jit--slow_path_bridge) | `JitContext` C-ABI & slow-path runtime helpers |

---

## References

### Uses / Redirects To
- [JIT Compilation Eligibility & Modes](spec--runtime--execution--jit--eligibility) — Documents target-gating (`x86_64`/`aarch64` non-Wasm under `jit` feature), function eligib
- [Cranelift `0.138` IR Translation & Optimizations](spec--runtime--execution--jit--codegen) — Specifies Cranelift `0.138` `FunctionBuilder` codegen (`MemFlagsData`, `BlockArg`, explici
- [JIT Slow-Path C-ABI Bridge (`JitContext`)](spec--runtime--execution--jit--slow_path_bridge) — Defines `JitContext` struct fields (`has_trap`, `vm_ptr`, `heap_ptr`, `cycle_collector_ena
- [Memory Model](spec--runtime--memory--README) — Inline ARC & cycle collector invariants.

### Used By / Referenced From
- [Execution Index](spec--runtime--execution--README) — Dispatches compiled functions when present.
- [DAP Launch](spec--toolchain--services--dap--launch) — Disables JIT during source debugging.
