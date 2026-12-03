> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/ffi/host_callbacks.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Native-to-Solix Host Callbacks

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/native/ffi.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Allows native extensions receiving `Value::FnPtr` callbacks to invoke Solix functions/lambdas safely via `VirtualMachine` re-entry, catching panics via `invoke_caught` (`R0015`).

## FFI Specification
* Allows native extensions receiving `Value::FnPtr` callbacks to invoke Solix functions/lambdas safely via `VirtualMachine` re-entry, catching panics via `invoke_caught` (`R0015`).

---

## References

### Uses / Redirects To
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
- [Native Registry](spec--runtime--execution--native_registry) — Symbol resolution.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0015`, `R0022`, `R0025`.

### Used By / Referenced From
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
