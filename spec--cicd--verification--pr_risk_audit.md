> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/pr_risk_audit.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Non-Blocking CODEOWNERS Risk Auditor (`pr_risk_audit.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/ci/pr_risk_audit.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Audits diffs against protected `.github/CODEOWNERS` paths, attaches/removes the `sensitive` label, emits Markdown summaries, and always exits `0`.

## Gate Contract
* Audits diffs against protected `.github/CODEOWNERS` paths, attaches/removes the `sensitive` label, emits Markdown summaries, and always exits `0`.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
