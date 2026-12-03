> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/call_frames.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Call Frame ABI (`CallFrame`, 32 Bytes)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/frame/call_frame.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Compile-time asserted 32-byte activation record storing `func_id`, `binary_id`, caller `ret_reg`, `reg_base` window offset, and cached `*const Instruction` (`inst_ptr`) bounded by `max_call_stack_depth` (`R0002`).

## Runtime Semantics
* Compile-time asserted 32-byte activation record storing `func_id`, `binary_id`, caller `ret_reg`, `reg_base` window offset, and cached `*const Instruction` (`inst_ptr`) bounded by `max_call_stack_depth` (`R0002`).

---

## References

### Uses / Redirects To
- [Execution Index](spec--runtime--execution--README) — Parent execution subsystem.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Traps raised on invalid execution state.

### Used By / Referenced From
- [Execution Index](spec--runtime--execution--README) — Parent execution group.
