> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/execution/native_registry.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Native Symbol Registry (`NativeRegistry`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/native/registry.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Resolves package-qualified, hash-prefixed (`<pkg>#<sha256_16>`), underscore-mangled, class-tail, and (when permitted) unqualified native callbacks via `resolve_symbol`.

## Runtime Semantics
* Resolves package-qualified, hash-prefixed (`<pkg>#<sha256_16>`), underscore-mangled, class-tail, and (when permitted) unqualified native callbacks via `resolve_symbol`.

---

## References

### Uses / Redirects To
- [Execution Index](spec--runtime--execution--README) — Parent execution subsystem.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — Traps raised on invalid execution state.

### Used By / Referenced From
- [Execution Index](spec--runtime--execution--README) — Parent execution group.
