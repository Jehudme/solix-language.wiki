> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/system/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# System, Process & VM Control Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/system/`](../../../../../libraries/solixlib/src/system/) |
| **Last Verified** | `2026-12-03` |

## Summary
Host OS environment variables, subprocess spawning, system console marker, cycle collector controls, and VM telemetry snapshots (`solix.system`).

## Module Types

| Spec | Description |
| :--- | :--- |
| [environment](spec--solixlib--system--environment) | Environment variables, working dir, CLI args & OS metadata. |
| [process](spec--solixlib--system--process) | Spawns child OS processes returning `ProcessResult`. |
| [process_result](spec--solixlib--system--process_result) | Captured exit code, stdout & stderr record. |
| [system_console](spec--solixlib--system--system_console) | System console namespace module (`solix.system`). |
| [vm](spec--solixlib--system--vm) | `Vm::collect_cycles()`, cycle threshold tuning & VM controls. |
| [vm_metrics](spec--solixlib--system--vm_metrics) | Structured runtime telemetry snapshot model. |

---

## References

### Uses / Redirects To
- [environment](spec--solixlib--system--environment) — Environment variables, working dir, CLI args & OS metadata.
- [process](spec--solixlib--system--process) — Spawns child OS processes returning `ProcessResult`.
- [process_result](spec--solixlib--system--process_result) — Captured exit code, stdout & stderr record.
- [system_console](spec--solixlib--system--system_console) — System console namespace module (`solix.system`).
- [vm](spec--solixlib--system--vm) — `Vm::collect_cycles()`, cycle threshold tuning & VM controls.
- [vm_metrics](spec--solixlib--system--vm_metrics) — Structured runtime telemetry snapshot model.
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Native `__native_solixlib` backing boundary.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent stdlib tree.
- [Cycle Collector Spec](spec--runtime--memory--cycle_collector) — Backed by `Vm::collect_cycles()`.
- [JIT Slow-Path Bridge](spec--runtime--execution--jit--slow_path_bridge) — Exposes VM metrics.
