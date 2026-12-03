> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/jit/codegen.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Cranelift `0.138` IR Translation & Optimizations

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/vm/jit/compiler.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies Cranelift `0.138` `FunctionBuilder` codegen (`MemFlagsData`, `BlockArg`, explicit `*_imm_{s,u}`), unboxed register typing (`i32`/`i64`/`f64`/`Ref`), tail-recursion loops, `heap_ptr` hoisting, `BlockOptState` null/heap caching, `Math::sqrt` -> `fsqrt`, inline `IncRef`/`DecRef` ARC fast paths, and monomorphic vtable guards.

## JIT Contract
* Specifies Cranelift `0.138` `FunctionBuilder` codegen (`MemFlagsData`, `BlockArg`, explicit `*_imm_{s,u}`), unboxed register typing (`i32`/`i64`/`f64`/`Ref`), tail-recursion loops, `heap_ptr` hoisting, `BlockOptState` null/heap caching, `Math::sqrt` -> `fsqrt`, inline `IncRef`/`DecRef` ARC fast paths, and monomorphic vtable guards.

---

## References

### Uses / Redirects To
- [JIT Index](spec--runtime--execution--jit--README) — Parent JIT group.
- [Interpreter Dispatch](spec--runtime--execution--interpreter) — Fallback & interop execution.

### Used By / Referenced From
- [JIT Index](spec--runtime--execution--jit--README) — Parent JIT group.
