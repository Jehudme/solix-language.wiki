> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/ffi/rust_sdk.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Rust FFI SDK (`solix-ffi`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `ffi/rust/src/lib.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Provides `#![forbid(unsafe_code)]`-friendly safe helpers over `SolixVmContext`, `SolixCValue`, `NativeRegistry`, checked array/field accessors, panic catching (`invoke_caught`), and `solix_export!` C-ABI export generation for Cargo `cdylib` plugins.

## FFI Specification
* Provides `#![forbid(unsafe_code)]`-friendly safe helpers over `SolixVmContext`, `SolixCValue`, `NativeRegistry`, checked array/field accessors, panic catching (`invoke_caught`), and `solix_export!` C-ABI export generation for Cargo `cdylib` plugins.

---

## References

### Uses / Redirects To
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
- [Native Registry](spec--runtime--execution--native_registry) — Symbol resolution.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0015`, `R0022`, `R0025`.

### Used By / Referenced From
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
- [Native Rust Guide](guide--11_native_rust) — Tutorial using `solix-ffi`.
