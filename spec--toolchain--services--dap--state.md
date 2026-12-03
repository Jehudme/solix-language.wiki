> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/dap/state.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Threads, Stack Frames, Scopes & Variables (`state.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-dap/src/state.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Exposes VM call stacks via `inspect_frame_locals`, object fields via `inspect_object_fields`, and arrays via `inspect_array_elements` inside structured variable references.

## DAP Contract
* Exposes VM call stacks via `inspect_frame_locals`, object fields via `inspect_object_fields`, and arrays via `inspect_array_elements` inside structured variable references.

---

## References

### Uses / Redirects To
- [DAP Index](spec--toolchain--services--dap--README) — Parent DAP subsystem.
- [Virtual Machine](spec--runtime--embedding--virtual_machine) — Underlying VM execution.

### Used By / Referenced From
- [DAP Index](spec--toolchain--services--dap--README) — Parent DAP subsystem.
