> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/architecture/runtime.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Runtime Virtual Machine Architecture

| Field | Value |
| :--- | :--- |
| **Tier** | Architecture |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/crates/solix-runtime), [`ffi/c/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/ffi/c), [`ffi/rust/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/ffi/rust) |
| **Last Verified** | `2026-12-03` |

## Summary
The Runtime Architecture executes compiled `.slxb` and `.slxp` programs on a 64-bit register virtual machine equipped with load-time verification, optional Cranelift JIT compilation (`x86_64`/`aarch64`), deterministic ARC heap memory with bounded synchronous cycle collection, C/Rust native FFI interoperability, and host embedding APIs.

> [!CAUTION]
> While container/loader crates enforce `#![forbid(unsafe_code)]`, performance-critical VM fast paths, JIT trampolines, and FFI ABI marshalers isolate `unsafe` strictly inside `#![deny(unsafe_op_in_unsafe_fn)]` modules governed by explicit `// SAFETY:` invariants.

---

## Execution & Memory Subsystem Map

```mermaid
flowchart TD
    Host["Host / Toolchain Runner"] --> Opts["RuntimeOptions & VirtualMachine"]
    Opts --> Loader["Container Loader, Dependency Check & Verifier"]
    Loader --> Dispatch["Register VM Interpreter + Quickening"]
    Dispatch --> Jit["Cranelift 0.138 Tiered/Eager JIT"]
    Dispatch --> Heap["VirtualHeap (8B BlockHeader + ARC + Cycle Collector)"]
    Dispatch --> Unwind["Table-Driven Exception Unwinder"]
    Dispatch --> Ffi["NativeRegistry & C/Rust FFI Bridge"]
```

* **Loader & Verifier:** Parses `.slxb`/`.slxp`, verifies dependency SHA-256 checksums (unless bypassed via `--no-verify`), validates opcode/register/jump bounds (`verifier.rs`), resolves duplicate-free content-addressed symbols, executes dependency `@init` blocks post-order, and locates public entrypoints.
* **Register Dispatch & JIT:** Executes fixed 8-byte instruction words over 32-byte `CallFrame`s, monomorphic vtable quickening, built-in intrinsics, and lazy Cranelift `0.138` native codegen (`JitMode::{Off, Tiered, Eager}`).
* **Deterministic ARC Memory & FFI:** Manages segregated free-list heap blocks (`VirtualHeap`), immediate refcount zeroing + `~ClassName()` destructors, Bacon-Rajan cycle collection, exception unwinding, `R0000`–`R0027` runtime traps, and the `solix_vm_*` / `solix-ffi` native plugin boundary.

---

## References

### Uses / Redirects To
- [Runtime Specifications Index](spec--runtime--README) — Entrypoint into loader, execution/JIT, memory, FFI, embedding & trap specs.
- [Compilation Architecture](architecture--compilation) — Produces `.slxb`/`.slxp` bytecode containers, ARC drops, and exception tables.

### Used By / Referenced From
- [Architectures Index](architecture--README) — Top-level architecture hub.
- [Runtime Specifications Index](spec--runtime--README) — Child specification tree.
- [Toolchain Architecture](architecture--toolchain) — Executes binaries via `run`, `test`, and `dap`.
- [Language Architecture](architecture--language) — Backs language semantics (`weak`, destructors, `throw`, virtual calls).
- [Solixlib Architecture](architecture--solixlib) — Hosts `__native_solixlib` FFI bindings and `solix::system::Vm` APIs.
- [Native Rust Guide](guide--11_native_rust) — Tutorial for `solix-ffi` extensions.
- [Native C Guide](guide--12_native_c) — Tutorial for `solix::ffi` (`solix_ffi.h`) extensions.
