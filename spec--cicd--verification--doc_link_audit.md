> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/doc_link_audit.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Relative Link Integrity Auditor (`verify_doc_links.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/ci/verify_doc_links.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Audits every Markdown link across `README.md` and `docs/` outside fenced blocks to ensure zero dangling file targets.

## Gate Contract
* Audits every Markdown link across `README.md` and `docs/` outside fenced blocks to ensure zero dangling file targets.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification group.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Parent verification group.
