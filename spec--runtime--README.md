> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/runtime/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Runtime VM Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-runtime/src) |
| **Last Verified** | `2026-12-03` |

## Summary

The Solix Runtime VM specification tree defines the normative contracts governing how compiled `.slxb` bytecode containers and `.slxp` archives are loaded, verified, initialized, executed, and bridged to native host code. Rather than treating the virtual machine as an opaque interpreter loop, the runtime separates cold startup and verification from hot execution paths so that container parsing, dependency resolution, and static bytecode proofs never share unsafe boundaries with register-window dispatch or machine-code generation.

Every cold-path subsystem—including [container loading](spec--runtime--loader--README), heap metadata management under [the memory subsystem](spec--runtime--memory--README), and structured exception unwinding under [the errors subsystem](spec--runtime--errors--README)—is compiled under `#![forbid(unsafe_code)]`. These pure-Rust gates establish structural invariants before a single guest instruction runs, ensuring that deserialized class tables, relocated function indices, register windows, and branch targets are proven in-bounds ahead of execution.

> [!IMPORTANT]
> Performance-critical dispatch in [the execution engine](spec--runtime--execution--README), Cranelift JIT trampolines, and C-ABI native bridges enforce `#![deny(unsafe_op_in_unsafe_fn)]` inside leaf runtime modules while loader, verifier, and heap metadata paths remain pure safe Rust under `#![forbid(unsafe_code)]`.

Once the loader and verifier establish those invariants, [the embedding layer](spec--runtime--embedding--README) hands an immutable, relocated `RuntimeContext` to `VirtualMachine`, which executes topologically ordered `@init` static initializers and dispatches guest code through either the quickened register interpreter or Cranelift-compiled native code. Native plugins and standard library bindings integrate through [the FFI subsystem](spec--runtime--ffi--README), which enforces ABI layout compatibility and checksum validation before exposing host symbols.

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
- [Loader Index](spec--runtime--loader--README) — Specifies container deserialization, dependency SHA-256 verification, AOT bytecode verification, topological `@init` execution, and entrypoint resolution.
- [Execution Index](spec--runtime--execution--README) — Specifies the 64-bit register ISA, `Value` representation, `CallFrame` layout, interpreter loop, instruction quickening, builtins, `NativeRegistry`, and Cranelift JIT.
- [Memory Index](spec--runtime--memory--README) — Specifies `VirtualHeap`, the 8-byte `BlockHeader`, deterministic ARC reference counting, free-list deallocation, cycle collection, and stack unwinding.
- [FFI Index](spec--runtime--ffi--README) — Specifies the C-ABI struct layout, dynamic shared library loader, host callbacks, and the C and Rust native plugin SDKs.
- [Embedding Index](spec--runtime--embedding--README) — Specifies `RuntimeOptions`, `RuntimeContext`, and `VirtualMachine` host construction and invocation APIs.
- [Runtime Errors Index](spec--runtime--errors--README) — Specifies all runtime trap codes `R0000`–`R0027` and cycle-collector configuration error `E0341`.

### Used By / Referenced From
- [Runtime VM Architecture](architecture--runtime) — Delegates formal subsystem contracts from the end-to-end runtime architecture monograph to this specification index.
- [Specifications Hub](spec--README) — Lists the runtime specification tree as one of the six normative architecture domains.
- [Loader Index](spec--runtime--loader--README) — Links back to this root index as its parent runtime specification category.
- [Execution Index](spec--runtime--execution--README) — Links back to this root index as its parent runtime specification category.
- [Memory Index](spec--runtime--memory--README) — Links back to this root index as its parent runtime specification category.
- [FFI Index](spec--runtime--ffi--README) — Links back to this root index as its parent runtime specification category.
- [Embedding Index](spec--runtime--embedding--README) — Links back to this root index as its parent runtime specification category.
- [Runtime Errors Index](spec--runtime--errors--README) — Links back to this root index as its parent runtime specification category.
