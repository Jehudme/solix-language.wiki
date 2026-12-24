> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/runtime/execution/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# VM Execution & JIT Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/vm/`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-runtime/src/vm), [`crates/solix-common/src/bytecode/`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-common/src/bytecode) |
| **Last Verified** | `2026-12-23` |

## Summary

The Execution subsystem governs how verified Solix bytecode is decoded, dispatched, quickened, and optionally compiled to native machine code inside `VirtualMachine`. Rather than interpreting variable-length stack bytecodes, the Solix runtime executes fixed-width 8-byte register words defined by the [VM ISA](spec--runtime--execution--isa) over a contiguous `register_stack` partitioned into 32-byte [Call Frames](spec--runtime--execution--call_frames). Every register slot holds a strongly typed [Value Model](spec--runtime--execution--value_model) discriminant (`Null`, `Bool`, `I32`, `I64`, `F64`, `Ref`, or `FnPtr`), which bridges cleanly between safe Rust dispatch logic, NaN-boxed heap storage, and C-ABI native marshaling.

Execution begins once the [Loader Subsystem](spec--runtime--loader--README) has validated container checksums, populated `RuntimeContext`, and built `FunctionCodeSpan` descriptors for every loaded function. Package exports in `.slxp` binaries retain `ExportManifest` metadata—including `ExportedParameter.default_value` expressions and `api_header` declarations—so cross-package constructor/method calls and generic monomorphizations resolve identically to single-package builds. At runtime, [Interpreter Dispatch](spec--runtime--execution--interpreter) enters the monomorphized `run_fast_trap` loop, caching the active frame's `inst_ptr`, `pc`, and `reg_base` in local variables while routing error conditions through the compact 8-byte `VmTrap` wrapper. Virtual and interface method calls resolve through relocated `flat_vtables` and `flat_itables` described in [Objects & VTables](spec--runtime--execution--objects_and_vtables), and hot polymorphic or symbolic call sites are rewritten in place by [Inline Quickening](spec--runtime--execution--quickening) to eliminate repeated hash lookups and vtable indirections.

> [!IMPORTANT]
> While instruction encoding (`solix-common`) and value/frame metadata (`value/`, `frame/`, `objects/`) enforce `#![forbid(unsafe_code)]`, the hot interpreter loop (`vm/fast.rs`), engine (`vm/engine.rs`, including normalized `"package"` / `"binaries"` container metrics `36`–`38`), `ScopedContainerEnvGuard` (`vm/mod.rs`), and JIT backend (`vm/jit/`) operate under `#![deny(unsafe_op_in_unsafe_fn)]` and rely on bytecode verifier invariants to elide redundant per-instruction bounds checks.

When host or standard-library functions are invoked via `CallSymbol` or `CallNativeDirect`, execution crosses into [Built-in Intrinsics](spec--runtime--execution--builtins) or the [Native Registry](spec--runtime--execution--native_registry), while hot computational functions on supported 64-bit targets (`x86_64` and `aarch64`) can be promoted to native machine code by the [Cranelift JIT](spec--runtime--execution--jit--README) (which tracks `raw_i64_slots` on `Boxed` registers to preserve full 64-bit integers and defers `ThreadInterruptedException` delivery on `rt_safepoint_poll` entry polls until inside `try`/`finally` regions). Traps raised anywhere in the execution loop—from null dereferences (`R0005`) to stack overflows (`R0002`)—unwind through the exception handler and surface as structured codes documented in [Runtime Traps](spec--runtime--errors--runtime_traps).

## Execution Subsystems

| Component | Focus |
| :--- | :--- |
| [VM ISA](spec--runtime--execution--isa) | 8-byte instruction words (`Format A/B/C/Call`) and all 139 active opcode mnemonics |
| [Value Model](spec--runtime--execution--value_model) | Dual typed `Value` enum, 64-bit NaN-boxing, and 16-byte FFI tagged parts |
| [Call Frames](spec--runtime--execution--call_frames) | 32-byte `CallFrame`, sliding register windows, tail calls, and cached `inst_ptr` |
| [Objects & VTables](spec--runtime--execution--objects_and_vtables) | `ObjectInstance`, `ArrayInstance`, `TupleInstance`, `Closure`, `vtable`, and `itable` dispatch |
| [Interpreter Dispatch](spec--runtime--execution--interpreter) | `run_fast_trap`, `run_fast_step`, `VmTrap` ABI, leaf inlining, `MOD_MAGIC_TABLE`, and `tracing` startup/shutdown logs |
| [Inline Quickening](spec--runtime--execution--quickening) | In-place `CallSymbol`/`CallExtern`/`AllocObjectExtern` quickening and `MonomorphicCallSite` caches |
| [Built-in Intrinsics](spec--runtime--execution--builtins) | Built-in VM helpers, runtime intrinsics, and `RUNTIME` attribute reflection queries (`reflect_builtins.rs`) |
| [Native Registry](spec--runtime--execution--native_registry) | Qualified, hashed, and unhashed native symbol resolution |
| [Cranelift JIT](spec--runtime--execution--jit--README) | Tiered and eager native machine-code JIT engine |

---

## References

### Uses / Redirects To
- [VM ISA](spec--runtime--execution--isa) — Fixed-width 64-bit instruction set architecture and opcode encoding.
- [Value Model](spec--runtime--execution--value_model) — Runtime scalar, function-pointer, and heap-reference values.
- [Call Frames](spec--runtime--execution--call_frames) — Activation record layout, sliding register windows, and stack depth bounds.
- [Objects & VTables](spec--runtime--execution--objects_and_vtables) — Heap payload headers, virtual tables, and interface dispatch tables.
- [Interpreter Dispatch](spec--runtime--execution--interpreter) — Fast-path and single-step VM dispatch loops.
- [Inline Quickening](spec--runtime--execution--quickening) — Dynamic symbol, extern, allocation, and monomorphic call quickening.
- [Built-in Intrinsics](spec--runtime--execution--builtins) — VM built-in functions and runtime intrinsics.
- [Native Registry](spec--runtime--execution--native_registry) — FFI symbol registry and host callback resolution rules.
- [JIT Index](spec--runtime--execution--jit--README) — Cranelift JIT compilation engine and mode selection.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Trap codes `R0000`–`R0027` raised during execution.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime specification tree organizing all execution, memory, loader, and FFI subsystems.
- [Loader Index](spec--runtime--loader--README) — Verifies bytecode containers and constructs `RuntimeContext` before execution begins (relocating `Function`, `Parameter`, and `Block` attribute entries by `func_offset`).
- [Bytecode Emitter](spec--compilation--pipeline--emitter--bytecode_emitter) — Emits targeted 64-bit VM instructions conforming to the ISA.
