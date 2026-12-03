> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/loader/entry_resolution.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Entrypoint Discovery & Signature Validation

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-runtime/src/vm/engine.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Locates `public static` `Main::main` (or explicit `--entry` symbol), rejecting missing entrypoints (`R0008`) or invalid parameter/return signatures (`R0020`) and injecting CLI `string[] args` cleanly.

## Loader Contract
* Locates `public static` `Main::main` (or explicit `--entry` symbol), rejecting missing entrypoints (`R0008`) or invalid parameter/return signatures (`R0020`) and injecting CLI `string[] args` cleanly.

---

## References

### Uses / Redirects To
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0008`, `R0013`, `R0020`, `R0023`–`R0025`.
- [Target Kinds](spec--compilation--project_config--target_kinds) — Executable vs library distinction.
- [Method Declaration](spec--language--statements--declarations--method) — Static entrypoint declaration.

### Used By / Referenced From
- [Loader Index](spec--runtime--loader--README) — Parent loader group.
