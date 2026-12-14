> **Documentation Snapshot:** Published for **Solix v3.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.9.0/docs/spec/runtime/ffi/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Native FFI Interoperability Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/native/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/crates/solix-runtime/src/native), [`ffi/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/ffi) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix Native Foreign Function Interface (FFI) subsystem bridges managed Solix bytecode execution with ahead-of-time compiled C11, C++17, and Rust shared libraries. Because the `VirtualMachine` executes inside a deterministic Automatic Reference Counting (ARC) heap with 64-bit register windows and tagged runtime values, foreign extensions cannot directly dereference guest pointers or mutate VM registers without violating memory safety and reference-count invariants. To preserve isolation while supporting high-throughput native extensions (such as graphics bindings, cryptographic primitives, and `__native_solixlib`), Solix routes all foreign calls through a stable 16-byte C-ABI value envelope and an explicit function-pointer table.

At load time, the runtime discovers platform-matched shared libraries packaged under `bin/<target_triple>/` or supplied via `RuntimeOptions::native_libraries`, verifies SHA-256 digests against `native_library_checksums` when verification is enabled, and binds exported symbols into `NativeRegistry`. Every foreign invocation marshals guest `Value` operands into `SolixCValue` slots, passes a validated `SolixVmContext` table containing host heap and field accessors, and wraps the foreign call inside a `std::panic::catch_unwind` boundary so Rust panics or explicit `out_error` signals convert cleanly into `R0015` (`NativeFunctionError`) traps instead of unwinding across C frames.

> [!IMPORTANT]
> The FFI boundary enforces `#![deny(unsafe_op_in_unsafe_fn)]` inside `crates/solix-runtime/src/native/` while keeping value marshaling in `ffi/rust/src/value.rs` under `#![forbid(unsafe_code)]`. Native authors targeting C11/C++17 consume the single-header [C/C++ FFI SDK](spec--runtime--ffi--c_sdk), while Rust authors consume the zero-dependency `solix-ffi` crate documented in the [Rust FFI SDK](spec--runtime--ffi--rust_sdk).

## FFI Specifications

| Spec | Focus | Scope |
| :--- | :--- | :--- |
| [ABI Contract](spec--runtime--ffi--abi_contract) | `SolixCValue` layout, `SolixVmContext` magic, `SOLIX_ARRAY_TAG_*` & class VTable resolution | `crates/solix-runtime/src/native/ffi.rs`, `ffi/rust/src/context.rs` |
| [Native Library Loader](spec--runtime--ffi--native_loader) | `SharedLibraryLoader`, `__native_` filtering, `native_library_checksums` (`R0025`) & `solix_register_natives` | `crates/solix-runtime/src/native/ffi.rs`, `crates/solix-runtime/src/context.rs` |
| [Host Callbacks](spec--runtime--ffi--host_callbacks) | `NativeCallback` dispatch, `invoke_c_native`, `catch_unwind` boundaries & `FnPtr` representation (`R0015`) | `crates/solix-runtime/src/native/ffi.rs`, `crates/solix-runtime/src/native/registry.rs` |
| [C/C++ FFI SDK](spec--runtime--ffi--c_sdk) | `ffi/c/include/solix_ffi.h`, CMake `solix::ffi` target & all 29 `solix_vm_*` helpers | `ffi/c/include/solix_ffi.h`, `ffi/c/CMakeLists.txt` |
| [Rust FFI SDK](spec--runtime--ffi--rust_sdk) | `solix-ffi` safe wrappers, `NativeRegistry`, `invoke_caught` & `solix_export!` macro | `ffi/rust/src/lib.rs`, `ffi/rust/src/registry.rs`, `ffi/rust/src/value.rs` |

---

## References

### Uses / Redirects To
- [ABI Contract](spec--runtime--ffi--abi_contract) — Specifies the 16-byte `SolixCValue` tagged union, `SOLIX_VM_CONTEXT_MAGIC` validation, and `SolixVmContext` vtable layout shared by C and Rust.
- [Native Library Loader](spec--runtime--ffi--native_loader) — Details dynamic `.so`/`.dylib`/`.dll` discovery, SHA-256 tamper verification, and `solix_register_natives` symbol binding.
- [Host Callbacks](spec--runtime--ffi--host_callbacks) — Explains `invoke_c_native`, `std::panic::catch_unwind` unwinding guards, `out_error` propagation, and `Value::FnPtr` marshaling (with `sync_builtins` `FieldRepr::Bool` accepting JIT `Value::I32`/`Value::I64` booleans).
- [C/C++ FFI SDK](spec--runtime--ffi--c_sdk) — Documents `solix_ffi.h` constructors, registration macros, CMake integration, and all 29 exported `solix_vm_*` runtime bridge helpers.
- [Rust FFI SDK](spec--runtime--ffi--rust_sdk) — Covers the `solix-ffi` crate's safe wrappers, `SolixVmContext::validate`, `invoke_caught`, and `solix_export!` trampoline generation.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime specification directory organizing loader, execution, memory, FFI, embedding, and error contracts.
- [Native Modifier](spec--language--modifiers--native) — Language-level `native` method modifier syntax and compile-time binding rules that lower to FFI calls.
- [Solixlib Native Companion](spec--solixlib--packaging--native_companion) — Standard library native companion module (`__native_solixlib`) built against these FFI contracts.
- [Native Builders](spec--compilation--bundling--native_builders) — Toolchain and bundler rules for compiling and packaging native shared libraries into `.slxp` archives.
- [FFI CI Runner](spec--cicd--verification--ffi_runner) — Continuous integration workflow validating C11, C++17, and Rust FFI parity and ABI invariants.
- [Native Rust Guide](guide--11_native_rust) — Step-by-step developer tutorial for authoring a Rust `cdylib` plugin with `solix-ffi`.
- [Native C Guide](guide--12_native_c) — Step-by-step developer tutorial for authoring a C11/C++17 plugin with `solix_ffi.h`.
