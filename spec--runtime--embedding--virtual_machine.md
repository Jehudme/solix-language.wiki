> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/embedding/virtual_machine.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Virtual Machine Lifecycle (`VirtualMachine`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/vm/engine.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Constructs and initializes VM state (`new_initialized` / `try_new` running `@init` once), executes standalone `execute()`, supports reusable multi-entrypoint invocations (`invoke_entry`), exposes `VmTelemetry`, and performs deterministic RAII cleanup via `shutdown()` / `Drop`.

## Embedding API Contract
* Constructs and initializes VM state (`new_initialized` / `try_new` running `@init` once), executes standalone `execute()`, supports reusable multi-entrypoint invocations (`invoke_entry`), exposes `VmTelemetry`, and performs deterministic RAII cleanup via `shutdown()` / `Drop`.

---

## References

### Uses / Redirects To
- [Embedding Index](spec--runtime--embedding--README) — Parent embedding group.
- [Runtime Index](spec--runtime--README) — Subsystem execution, loader & memory contracts.

### Used By / Referenced From
- [Embedding Index](spec--runtime--embedding--README) — Parent embedding group.
