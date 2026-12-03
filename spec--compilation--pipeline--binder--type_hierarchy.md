> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/binder/type_hierarchy.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Pass 2: Inheritance & Type Hierarchy Verification

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/binder/passes/pass2_type_hierarchy.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Resolves superclass inheritance (`extends`), checks cycles (`E0204`), enforces `final` inheritance/override restrictions, verifies `override` compatibility (`E0207`), and requires implementation of all interface methods (`E0206`).

## Semantic Contract
* Resolves superclass inheritance (`extends`), checks cycles (`E0204`), enforces `final` inheritance/override restrictions, verifies `override` compatibility (`E0207`), and requires implementation of all interface methods (`E0206`).

---

## References

### Uses / Redirects To
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic failure codes.

### Used By / Referenced From
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
