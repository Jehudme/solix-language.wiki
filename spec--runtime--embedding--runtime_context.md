> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/embedding/runtime_context.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Coordinated Binary Context (`RuntimeContext`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/context.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Loads single or multiple dependent `.slxb` programs, validates dependency SHA-256 checksums, interns pooled constants, deduplicates content-addressed symbols (`R0024`), attaches native shared libraries, and exposes `BinaryProgram` metadata.

## Embedding API Contract
* Loads single or multiple dependent `.slxb` programs, validates dependency SHA-256 checksums, interns pooled constants, deduplicates content-addressed symbols (`R0024`), attaches native shared libraries, and exposes `BinaryProgram` metadata.

---

## References

### Uses / Redirects To
- [Embedding Index](spec--runtime--embedding--README) — Parent embedding group.
- [Runtime Index](spec--runtime--README) — Subsystem execution, loader & memory contracts.

### Used By / Referenced From
- [Embedding Index](spec--runtime--embedding--README) — Parent embedding group.
