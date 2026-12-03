> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# VM Execution & JIT Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/vm/`](../../../../../crates/solix-runtime/src/vm/), [`crates/solix-common/src/bytecode/`](../../../../../crates/solix-common/src/bytecode/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies the 64-bit register ISA, runtime value encoding, 32-byte call frames, vtables, fast interpreter dispatch, inline quickening, builtins, `NativeRegistry`, and Cranelift JIT compilation.

## Execution Subsystems

| Component | Focus |
| :--- | :--- |
| [VM ISA](spec--runtime--execution--isa) | 8-byte instruction words & all 139 active opcode mnemonics |
| [Value Model](spec--runtime--execution--value_model) | Unboxed & tagged 64-bit runtime `Value` representation |
| [Call Frames](spec--runtime--execution--call_frames) | 32-byte `CallFrame`, sliding register windows & cached `inst_ptr` |
| [Objects & VTables](spec--runtime--execution--objects_and_vtables) | Single-inheritance vtable & interface itable dispatch |
| [Interpreter Dispatch](spec--runtime--execution--interpreter) | `run_fast_trap`, `VmTrap` ABI, leaf calls & metrics gating |
| [Inline Quickening](spec--runtime--execution--quickening) | `CallSymbol`/`CallExtern`/`CallVirtual` runtime quickening |
| [Built-in Intrinsics](spec--runtime--execution--builtins) | Built-in VM helpers & runtime intrinsics |
| [Native Registry](spec--runtime--execution--native_registry) | Qualified, hashed & unhashed native symbol resolution |
| [Cranelift JIT](spec--runtime--execution--jit--README) | Tiered/eager native machine-code JIT engine |

---

## References

### Uses / Redirects To
- [VM ISA](spec--runtime--execution--isa) — Fixed-width 64-bit instruction set architecture.
- [Value Model](spec--runtime--execution--value_model) — Runtime scalar & heap reference values.
- [Call Frames](spec--runtime--execution--call_frames) — Activation record layout & stack discipline.
- [Objects & VTables](spec--runtime--execution--objects_and_vtables) — Virtual & interface method dispatch tables.
- [Interpreter Dispatch](spec--runtime--execution--interpreter) — Fast-path VM loop.
- [Inline Quickening](spec--runtime--execution--quickening) — Dynamic monomorphic & direct call quickening.
- [Built-in Intrinsics](spec--runtime--execution--builtins) — VM built-in functions.
- [Native Registry](spec--runtime--execution--native_registry) — FFI symbol registry & fallback rules.
- [JIT Index](spec--runtime--execution--jit--README) — Cranelift `0.138` JIT compilation engine.

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime tree.
- [Loader Index](spec--runtime--loader--README) — Feeds verified bytecode to execution.
- [Bytecode Emitter](spec--compilation--pipeline--emitter--bytecode_emitter) — Emits targeted VM instructions.
