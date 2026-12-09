> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/solixlib/system/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# System, Process & VM Control Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/system/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/system) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix.system` package provides Solix applications with host operating-system integration, child process orchestration, system-namespace console aliasing, and live virtual machine introspection. Rather than exposing raw OS descriptors, C environment pointers, or internal VM memory structures directly, `solix.system` wraps these capabilities in ARC-managed Solix classes whose lifecycles and error semantics integrate cleanly with standard exception handling and deterministic destruction.

Responsibilities across `solix.system` divide into four operational areas. Host environment and platform queries live in [`Environment`](spec--solixlib--system--environment), which exposes process-local virtualized environment variables, platform and CPU detection, process IDs, working and temporary directory helpers, process termination, and distribution container detection. Subprocess execution is split between [`Process`](spec--solixlib--system--process)—which configures arguments, spawns OS processes, captures streams, and enforces deterministic cleanup via `~Process()`—and [`ProcessResult`](spec--solixlib--system--process_result), an immutable-by-convention record carrying the captured exit code, standard output, and standard error. Terminal I/O convenience is provided by the compile-time namespace alias `solix.system.Console` ([`Console.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/system/Console.slx): `alias Console = solix::io::Console;`), which re-exports [`solix.io.Console`](spec--solixlib--io--console) into `solix.system` with zero bytecode or FFI overhead. Finally, runtime telemetry and garbage-collection tuning are exposed through [`Vm`](spec--solixlib--system--vm) and its 56-channel [`VmMetrics`](spec--solixlib--system--vm_metrics) snapshot model.

> [!NOTE]
> All host-facing operations in [`Environment`](spec--solixlib--system--environment), [`Process`](spec--solixlib--system--process), and [`Vm`](spec--solixlib--system--vm) delegate through `private static native` bindings into [`sys_process.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/natives/solixlib_native/src/sys_process.rs) inside the `__native_solixlib` companion crate ([Native Companion](spec--solixlib--packaging--native_companion)). Pure Solix declarations such as [`ProcessResult`](spec--solixlib--system--process_result), [`VmMetrics`](spec--solixlib--system--vm_metrics), and the `solix.system.Console` alias (`alias Console = solix::io::Console;` targeting [`solix.io.Console`](spec--solixlib--io--console)) execute with zero FFI overhead of their own.

## Module Types

| Spec | Description |
| :--- | :--- |
| [environment](spec--solixlib--system--environment) | Environment variables, host OS/CPU metadata, directories, process ID/exit, and container detection (`Environment`). |
| [process](spec--solixlib--system--process) | Child OS process builder, lifecycle controller, stream reader, and deterministic `~Process()` destructor (`Process`). |
| [process_result](spec--solixlib--system--process_result) | Captured exit code, standard output, and standard error record implementing `IStringable` (`ProcessResult`). |
| [Console (`solix.io`)](spec--solixlib--io--console) | Re-exported as `solix.system.Console` via `alias Console = solix::io::Console;` in `system/Console.slx`. |
| [vm](spec--solixlib--system--vm) | 56-channel VM telemetry queries, container predicates, and synchronous cycle collector controls (`Vm`). |
| [vm_metrics](spec--solixlib--system--vm_metrics) | Structured 56-field `int64` runtime telemetry snapshot populated by `Vm::metrics()` (`VmMetrics`). |

---

## References

### Uses / Redirects To
- [environment](spec--solixlib--system--environment) — Specifies `Environment` static methods for environment variables, host platform metadata, directories, process exit, and container kind detection.
- [process](spec--solixlib--system--process) — Specifies `Process` constructors, argument serialization, native handle management, stream capture, and `~Process()` cleanup.
- [process_result](spec--solixlib--system--process_result) — Specifies `ProcessResult` fields, constructors, `success()`, and `IStringable::to_string()` behavior.
- [Console (`solix.io`)](spec--solixlib--io--console) — Canonical specification for `Console`, re-exported into `solix.system` via `alias Console = solix::io::Console;`.
- [vm](spec--solixlib--system--vm) — Specifies `Vm::get_metric`, `Vm::metrics`, container predicates, `Vm::collect_cycles`, and `Vm::set_cycle_threshold`.
- [vm_metrics](spec--solixlib--system--vm_metrics) — Documents all 56 `int64` telemetry channels (`0..=55`) exposed on `VmMetrics`.
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Documents the `__native_solixlib` (`solixlib_native`) FFI boundary and `sys_process.rs` symbol registration.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Lists `solix.system` as the standard library subsystem for host environment, subprocesses, and VM introspection.
- [Solixlib Architecture](architecture--solixlib) — Summarizes `solix.system` types, `PROCESS_TABLE` handle management, and 56-channel `VmMetrics` telemetry.
- [Cycle Collector Spec](spec--runtime--memory--cycle_collector) — References `Vm::collect_cycles()` and `Vm::set_cycle_threshold()` as guest-level cycle collection triggers.
- [JIT Slow-Path Bridge](spec--runtime--execution--jit--slow_path_bridge) — Documents VM-side telemetry counters surfaced alongside runtime execution.
