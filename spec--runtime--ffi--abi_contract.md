> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/ffi/abi_contract.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# C-ABI `SolixCValue` & `SolixVmContext` Contract

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/native/ffi.rs, ffi/rust/src/context.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Defines `#[repr(C)]` `SolixCValue` tags (`TAG_NULL`, `TAG_I32`, `TAG_I64`, `TAG_F64`, `TAG_BOOL`, `TAG_FNPTR`, `TAG_REF`), `SOLIX_VM_CONTEXT_MAGIC` sentinel checks, `SOLIX_ARRAY_TAG_*` constants, and `solix_vm_get_class_vtable_id` active-frame `binary_id` lookup.

## FFI Specification
* Defines `#[repr(C)]` `SolixCValue` tags (`TAG_NULL`, `TAG_I32`, `TAG_I64`, `TAG_F64`, `TAG_BOOL`, `TAG_FNPTR`, `TAG_REF`), `SOLIX_VM_CONTEXT_MAGIC` sentinel checks, `SOLIX_ARRAY_TAG_*` constants, and `solix_vm_get_class_vtable_id` active-frame `binary_id` lookup.

---

## References

### Uses / Redirects To
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
- [Native Registry](spec--runtime--execution--native_registry) — Symbol resolution.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0015`, `R0022`, `R0025`.

### Used By / Referenced From
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
