> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/publishing/version_bump.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Package Version Bumper (`bump_solix_projects.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/release/bump_solix_projects.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Reads Conventional Commits affecting `libraries/*` and `examples/*`, bumps `manifest.yaml` versions cleanly, cascades dependent package requirements, and prepends project `CHANGELOG.md` entries.

## Publishing Contract
* Reads Conventional Commits affecting `libraries/*` and `examples/*`, bumps `manifest.yaml` versions cleanly, cascades dependent package requirements, and prepends project `CHANGELOG.md` entries.

---

## References

### Uses / Redirects To
- [Publishing Index](spec--cicd--publishing--README) — Parent publishing group.

### Used By / Referenced From
- [Publishing Index](spec--cicd--publishing--README) — Parent publishing group.
