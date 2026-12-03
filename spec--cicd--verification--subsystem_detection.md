> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/subsystem_detection.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Changed Subsystem Detector (`detect_changed_subsystems.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/ci/detect_changed_subsystems.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Inspects PR file diffs against `origin/dev` to compute `docs_only`, `benchmarks_needed`, Rust/library/VS Code dirty flags so doc-only PRs skip redundant heavy test/benchmark jobs cleanly.

## Gate Contract
* Inspects PR file diffs against `origin/dev` to compute `docs_only`, `benchmarks_needed`, Rust/library/VS Code dirty flags so doc-only PRs skip redundant heavy test/benchmark jobs cleanly.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
