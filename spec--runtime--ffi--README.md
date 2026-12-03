> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/ffi/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Native FFI Interoperability Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/native/`](../../../../../crates/solix-runtime/src/native/), [`ffi/`](../../../../../ffi/) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines the C-ABI `SolixCValue` / `SolixVmContext` contract, shared library loader, host VM callbacks, and official C/C++ and Rust plugin SDKs.

## FFI Specifications

| Spec | Focus |
| :--- | :--- |
| [ABI Contract](spec--runtime--ffi--abi_contract) | `SolixCValue`, `SolixVmContext` magic & `SOLIX_ARRAY_TAG_*` |
| [Native Library Loader](spec--runtime--ffi--native_loader) | `SharedLibraryLoader`, `__native_` prefix & `solix_register_natives` |
| [Host Callbacks](spec--runtime--ffi--host_callbacks) | Function pointers (`FnPtr`) invoked back from native code |
| [C/C++ FFI SDK](spec--runtime--ffi--c_sdk) | `ffi/c/include/solix_ffi.h` & all 29 `solix_vm_*` helpers |
| [Rust FFI SDK](spec--runtime--ffi--rust_sdk) | `solix-ffi` safe wrappers & `solix_export!` macro |

---

## References

### Uses / Redirects To
- [ABI Contract](spec--runtime--ffi--abi_contract) — Stable binary layout across C and Rust.
- [Native Loader](spec--runtime--ffi--native_loader) — Dynamic `.so`/`.dylib`/`.dll` discovery and binding.
- [Host Callbacks](spec--runtime--ffi--host_callbacks) — Calling Solix closures/functions from native extensions.
- [C/C++ FFI SDK](spec--runtime--ffi--c_sdk) — `solix_ffi.h` header helpers (`solix_vm_*`).
- [Rust FFI SDK](spec--runtime--ffi--rust_sdk) — `solix-ffi` Cargo SDK.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime tree.
- [Native Modifier](spec--language--modifiers--native) — `native` method syntax.
- [Solixlib Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` consumer.
- [Native Builders](spec--compilation--bundling--native_builders) — Packaging native plugins into `.slxp`.
- [FFI CI Runner](spec--cicd--verification--ffi_runner) — Executes C/C++/Rust FFI test suite.
- [Native Rust Guide](guide--11_native_rust) — Rust extension tutorial.
- [Native C Guide](guide--12_native_c) — C extension tutorial.
