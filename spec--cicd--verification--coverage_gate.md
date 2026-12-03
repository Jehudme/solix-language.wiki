> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/coverage_gate.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Code Coverage Floor & Summary (`render_coverage_summary.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/ci/render_coverage_summary.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Renders per-crate `cargo-llvm-cov` metrics (`Total`, `Executed`, `Missed`, `Coverage %`) into sticky PR comments and enforces the 55% minimum coverage floor.

## Gate Contract
* Renders per-crate `cargo-llvm-cov` metrics (`Total`, `Executed`, `Missed`, `Coverage %`) into sticky PR comments and enforces the 55% minimum coverage floor.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
