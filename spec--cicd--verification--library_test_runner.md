> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/library_test_runner.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Standard Library Test Runner (`run_library_tests_with_recovery.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/ci/run_library_tests_with_recovery.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Executes `solix test` across `libraries/` (including `solixlib`), recovering cleanly from stale bytecode caches via clean rebuilds when runtime ABI changes.

## Gate Contract
* Executes `solix test` across `libraries/` (including `solixlib`), recovering cleanly from stale bytecode caches via clean rebuilds when runtime ABI changes.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
