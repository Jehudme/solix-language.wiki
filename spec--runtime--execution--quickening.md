> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/quickening.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Inline Call & Field Quickening

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/vm/fast.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Rewrites hot `CallSymbol` -> `CallNativeDirect` (strictly guarded on `native_fn.is_some()`), `CallExtern` -> `CallDirect`, `AllocObjectExtern` -> `AllocObject`, and `CallVirtual` -> `CallVirtualDirect` via `MonomorphicCallSite`.

## Runtime Semantics
* Rewrites hot `CallSymbol` -> `CallNativeDirect` (strictly guarded on `native_fn.is_some()`), `CallExtern` -> `CallDirect`, `AllocObjectExtern` -> `AllocObject`, and `CallVirtual` -> `CallVirtualDirect` via `MonomorphicCallSite`.

---

## References

### Uses / Redirects To
- [Execution Index](spec--runtime--execution--README) — Parent execution subsystem.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Traps raised on invalid execution state.

### Used By / Referenced From
- [Execution Index](spec--runtime--execution--README) — Parent execution group.
