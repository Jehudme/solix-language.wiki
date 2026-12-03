> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/ffi/c_sdk.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# C/C++ FFI SDK (`solix::ffi` / `solix_ffi.h`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`ffi/c/include/solix_ffi.h`](../../../../../ffi/c/include/solix_ffi.h), [`crates/solix-runtime/src/native/ffi.rs`](../../../../../crates/solix-runtime/src/native/ffi.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Single-header C11 / C++17 SDK exporting `SolixCValue`, `SolixVmContext`, helper constructors, and all 29 `solix_vm_*` runtime bridge helpers.

> [!IMPORTANT]
> C/C++ native libraries compile as shared libraries prefixed `__native_<name>` (or `lib__native_<name>`) and link via `ffi/c/CMakeLists.txt` (`solix::ffi`).

## Exported `solix_vm_*` Runtime Helpers (29)

| Helper Symbol | Contract |
| :--- | :--- |
| `solix_vm_context_from_ptr` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_read_bytes` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_alloc_string_len` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_alloc_string` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_read_string_alloc` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_alloc_chars` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_alloc_byte_array` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_alloc_array` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_array_len` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_array_get_u64` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_array_set_u64` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_get_class_vtable_id` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_alloc_object` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_get_field_i32` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_set_field_i32` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_read_field_u64` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_write_field_u64` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_get_field_i32_by_index` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_set_field_i32_by_index` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_get_field_i32_by_offset` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_set_field_i32_by_offset` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_read_field_u64_by_index` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_write_field_u64_by_index` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_read_field_u64_by_offset` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_write_field_u64_by_offset` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_get_metric` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_collect_cycles` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_set_cycle_threshold` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |
| `solix_vm_set_error` | Stable C-ABI vtable helper in `solix_ffi.h` & `native/ffi.rs` |

---

## References

### Uses / Redirects To
- [FFI Index](spec--runtime--ffi--README) — Parent FFI architecture.
- [ABI Contract](spec--runtime--ffi--abi_contract) — Underlying `#[repr(C)]` layouts.
- [Native Loader](spec--runtime--ffi--native_loader) — Shared library initialization & symbol probe.

### Used By / Referenced From
- [FFI Index](spec--runtime--ffi--README) — Parent FFI group.
- [Native C Guide](guide--12_native_c) — Tutorial using `solix_ffi.h`.
- [FFI CI Runner](spec--cicd--verification--ffi_runner) — Tests C/C++ FFI parity.
