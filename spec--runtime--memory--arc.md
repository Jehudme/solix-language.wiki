> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/memory/arc.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Deterministic Automatic Reference Counting (ARC)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/memory/arc.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Retains (`inc_ref`) and releases (`dec_ref`) heap references deterministically on assignments and scope exits; triggers immediate destructor (`~ClassName()`) execution when strong `ref_count == 0`, respects `FLAG_WEAK` non-owning references, and buffers cycle-capable decrements when cycles exist.

## Memory Contract
* Retains (`inc_ref`) and releases (`dec_ref`) heap references deterministically on assignments and scope exits; triggers immediate destructor (`~ClassName()`) execution when strong `ref_count == 0`, respects `FLAG_WEAK` non-owning references, and buffers cycle-capable decrements when cycles exist.

---

## References

### Uses / Redirects To
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Memory & unwinding traps.
- [Weak Modifier](spec--language--modifiers--weak) — Non-owning `weak` field syntax.
- [Destructor Declaration](spec--language--statements--declarations--destructor) — Deterministic cleanup hooks.

### Used By / Referenced From
- [Memory Index](spec--runtime--memory--README) — Parent memory group.
