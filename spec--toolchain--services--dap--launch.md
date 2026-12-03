> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/dap/launch.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Debuggee Compilation & Launch Pipeline (`server.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-dap/src/server.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Compiles target `.slx` or `.slxp` with `debug_symbols = true`, `jit_mode = JitMode::Off`, inferred root package metadata (`infer_root_package_from_sources`), and attaches `VmDebugHook`.

## DAP Contract
* Compiles target `.slx` or `.slxp` with `debug_symbols = true`, `jit_mode = JitMode::Off`, inferred root package metadata (`infer_root_package_from_sources`), and attaches `VmDebugHook`.

---

## References

### Uses / Redirects To
- [DAP Index](spec--toolchain--services--dap--README) — Parent DAP subsystem.
- [Virtual Machine](spec--runtime--embedding--virtual_machine) — Underlying VM execution.

### Used By / Referenced From
- [DAP Index](spec--toolchain--services--dap--README) — Parent DAP subsystem.
