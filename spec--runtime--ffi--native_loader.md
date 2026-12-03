> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/ffi/native_loader.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dynamic Native Library Loader (`SharedLibraryLoader`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/native/ffi.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Extracts platform-matched shared libraries from `.slxp` `bin/<target_triple>/`, validates `native_library_checksums` (`R0025`), invokes optional `solix_register_natives`, and resolves `NativeRegistry` symbols (`R0022`).

## FFI Specification
* Extracts platform-matched shared libraries from `.slxp` `bin/<target_triple>/`, validates `native_library_checksums` (`R0025`), invokes optional `solix_register_natives`, and resolves `NativeRegistry` symbols (`R0022`).

---

## References

### Uses / Redirects To
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
- [Native Registry](spec--runtime--execution--native_registry) — Symbol resolution.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0015`, `R0022`, `R0025`.

### Used By / Referenced From
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
