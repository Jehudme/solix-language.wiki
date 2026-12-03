> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/embedding/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Host VM Embedding Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-runtime/src/options.rs`](../../../../../crates/solix-runtime/src/options.rs), [`crates/solix-runtime/src/context.rs`](../../../../../crates/solix-runtime/src/context.rs), [`crates/solix-runtime/src/vm/engine.rs`](../../../../../crates/solix-runtime/src/vm/engine.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies the public Rust embedding API (`RuntimeOptions`, `RuntimeContext`, `VirtualMachine`) for executing and controlling Solix bytecode inside host applications.

## Embedding Entrypoints

| Type | Responsibility |
| :--- | :--- |
| [Runtime Options](spec--runtime--embedding--runtime_options) | Heap, stack, JIT, cycle collector & I/O sink configuration |
| [Runtime Context](spec--runtime--embedding--runtime_context) | Multi-binary loading, SHA-256 validation & symbol tables |
| [Virtual Machine](spec--runtime--embedding--virtual_machine) | `@init`, `execute`, `invoke_entry`, telemetry & `shutdown` |

---

## References

### Uses / Redirects To
- [Runtime Configuration (`RuntimeOptions`)](spec--runtime--embedding--runtime_options) — Configures `heap_size` (`DEFAULT_HEAP_SIZE = 64 MiB`), `max_call_stack_depth` (`DEFAULT_MA
- [Coordinated Binary Context (`RuntimeContext`)](spec--runtime--embedding--runtime_context) — Loads single or multiple dependent `.slxb` programs, validates dependency SHA-256 checksum
- [Virtual Machine Lifecycle (`VirtualMachine`)](spec--runtime--embedding--virtual_machine) — Constructs and initializes VM state (`new_initialized` / `try_new` running `@init` once), 

### Used By / Referenced From
- [Runtime Index](spec--runtime--README) — Parent runtime tree.
- [Toolchain Run Command](spec--toolchain--commands--run) — CLI runner embedding `VirtualMachine`.
- [DAP Launch](spec--toolchain--services--dap--launch) — Attaches `VmDebugHook` onto `VirtualMachine`.
