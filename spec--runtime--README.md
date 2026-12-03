> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Runtime VM Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/`](../../../../crates/solix-runtime/src/) |
| **Last Verified** | `2026-12-03` |

## Summary
Organizes all normative specifications for container loading, bytecode verification, 64-bit register VM dispatch, Cranelift JIT codegen, ARC heap management, FFI SDKs, embedding APIs, and runtime traps.

> [!IMPORTANT]
> Performance-critical dispatch, JIT trampolines, and FFI ABI bridges enforce `#![deny(unsafe_op_in_unsafe_fn)]` inside leaf runtime modules while loader/verifier/heap metadata paths remain pure safe Rust.

## Runtime Subsystems

| Group | Scope | Link |
| :--- | :--- | :--- |
| **Loader** | Binary deserialization, dependency SHA-256 verification, bytecode verifier, `@init` & entrypoint resolution | [loader/README.md](spec--runtime--loader--README) |
| **Execution** | 64-bit ISA, `Value`, 32B `CallFrame`, interpreter, quickening, builtins, `NativeRegistry` & Cranelift JIT | [execution/README.md](spec--runtime--execution--README) |
| **Memory** | `VirtualHeap`, 8B `BlockHeader`, deterministic ARC, free-list deallocator, cycle collector & unwinder | [memory/README.md](spec--runtime--memory--README) |
| **FFI** | C-ABI layout, shared library loader, host callbacks, C SDK (`solix_ffi.h`) & Rust SDK (`solix-ffi`) | [ffi/README.md](spec--runtime--ffi--README) |
| **Embedding** | `RuntimeOptions`, `RuntimeContext` & `VirtualMachine` host lifecycle APIs | [embedding/README.md](spec--runtime--embedding--README) |
| **Errors** | Runtime traps `R0000`–`R0027` & cycle configuration error `E0341` | [errors/README.md](spec--runtime--errors--README) |

---

## References

### Uses / Redirects To
- [Loader Index](spec--runtime--loader--README) — Container verification and initialization.
- [Execution Index](spec--runtime--execution--README) — ISA, VM dispatch, quickening & Cranelift JIT.
- [Memory Index](spec--runtime--memory--README) — VirtualHeap, ARC, cycle collection & unwinding.
- [FFI Index](spec--runtime--ffi--README) — C and Rust native plugin SDKs.
- [Embedding Index](spec--runtime--embedding--README) — Host VM construction and invocation APIs.
- [Runtime Errors Index](spec--runtime--errors--README) — Trap codes `R0000`–`R0027` & `E0341`.

### Used By / Referenced From
- [Runtime VM Architecture](architecture--runtime) — Parent domain architecture.
- [Specifications Hub](spec--README) — Top-level specification tree.
- [Loader Index](spec--runtime--loader--README) — Child group.
- [Execution Index](spec--runtime--execution--README) — Child group.
- [Memory Index](spec--runtime--memory--README) — Child group.
- [FFI Index](spec--runtime--ffi--README) — Child group.
- [Embedding Index](spec--runtime--embedding--README) — Child group.
- [Runtime Errors Index](spec--runtime--errors--README) — Child group.
