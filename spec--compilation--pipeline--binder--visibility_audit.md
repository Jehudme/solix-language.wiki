> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/binder/visibility_audit.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Visibility & Package Leak Audit

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Enforces `public`/`protected`/`private`/`internal` member access rules (`E0208`, `E0209`) and rejects exported public APIs referencing `private` dependency types (`E0327`, `E0328`).

## Semantic Contract
* Enforces `public`/`protected`/`private`/`internal` member access rules (`E0208`, `E0209`) and rejects exported public APIs referencing `private` dependency types (`E0327`, `E0328`).

---

## References

### Uses / Redirects To
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic failure codes.

### Used By / Referenced From
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
