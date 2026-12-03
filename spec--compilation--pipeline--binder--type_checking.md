> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/pipeline/binder/type_checking.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Pass 3: Expression & Statement Type Checking

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Type-checks all method bodies, populates `node_types` and `resolved_symbols` for LSP hover/navigation, verifies return-path exhaustiveness (`E0212`), `const` immutability (`E0210`), `::` vs `.` separation, and standalone expression validity (`E0324`).

## Semantic Contract
* Type-checks all method bodies, populates `node_types` and `resolved_symbols` for LSP hover/navigation, verifies return-path exhaustiveness (`E0212`), `const` immutability (`E0210`), `::` vs `.` separation, and standalone expression validity (`E0324`).

---

## References

### Uses / Redirects To
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic failure codes.

### Used By / Referenced From
- [Binder Index](spec--compilation--pipeline--binder--README) — Parent semantic binder.
