> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/workflows/pr_discussion_sync.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Fork PR Discussion Sync Workflow (`pr-discussion-sync.yml`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `.github/workflows/pr-discussion-sync.yml` |
| **Last Verified** | `2026-12-03` |

## Summary
Triggers on `workflow_run` completion of `Solix Continuous Integration` for external fork PRs (`head_repository != repository`), downloading uploaded Markdown artifacts (`pr-risk-audit`, `pr-benchmark-report`, `pr-coverage-report`) and upserting sticky comments + `sensitive` labels cleanly.

> [!IMPORTANT]
> Third-party actions **MUST** pin full 40-character commit SHAs alongside exact version comments (`# vX.Y.Z`) enforced by `zizmor` and `GL-0014`.

## Trigger, Permissions & Execution Contract
* Triggers on `workflow_run` completion of `Solix Continuous Integration` for external fork PRs (`head_repository != repository`), downloading uploaded Markdown artifacts (`pr-risk-audit`, `pr-benchmark-report`, `pr-coverage-report`) and upserting sticky comments + `sensitive` labels cleanly.

---

## References

### Uses / Redirects To
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
- [Verification Index](spec--cicd--verification--README) — CI gates executed.
- [Publishing Index](spec--cicd--publishing--README) — Release scripts executed.

### Used By / Referenced From
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
