> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/interpreter.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Fast-Path Interpreter Loop (`run_fast_trap`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/vm/fast.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Monomorphized `<false, TRACK_METRICS>` dispatch loop pairing direct register writebacks, compact `VmTrap` error ABI, trivial leaf inline evaluation, `idiv`-free `MOD_MAGIC_TABLE` modulo, and outlined cold handlers.

## Runtime Semantics
* Monomorphized `<false, TRACK_METRICS>` dispatch loop pairing direct register writebacks, compact `VmTrap` error ABI, trivial leaf inline evaluation, `idiv`-free `MOD_MAGIC_TABLE` modulo, and outlined cold handlers.

---

## References

### Uses / Redirects To
- [Execution Index](spec--runtime--execution--README) — Parent execution subsystem.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Traps raised on invalid execution state.

### Used By / Referenced From
- [Execution Index](spec--runtime--execution--README) — Parent execution group.
