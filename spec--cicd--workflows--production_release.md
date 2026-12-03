> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/workflows/production_release.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Production Release Workflow (`release.yml`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `.github/workflows/release.yml` |
| **Last Verified** | `2026-12-03` |

## Summary
Maintainer-dispatched release pipeline promoting `dev -> master`: validates SemVer, runs cargo/project version bumps (`prepare_release_train.py`), builds multi-target `.slxp` stdlib, cross-platform installers, creates immutable `vX.Y.Z` tag/release, publishes crates, mirrors GitHub Wiki, and syncs release commit back to `dev`.

> [!IMPORTANT]
> Third-party actions **MUST** pin full 40-character commit SHAs alongside exact version comments (`# vX.Y.Z`) enforced by `zizmor` and `GL-0014`.

## Trigger, Permissions & Execution Contract
* Maintainer-dispatched release pipeline promoting `dev -> master`: validates SemVer, runs cargo/project version bumps (`prepare_release_train.py`), builds multi-target `.slxp` stdlib, cross-platform installers, creates immutable `vX.Y.Z` tag/release, publishes crates, mirrors GitHub Wiki, and syncs release commit back to `dev`.

---

## References

### Uses / Redirects To
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
- [Verification Index](spec--cicd--verification--README) — CI gates executed.
- [Publishing Index](spec--cicd--publishing--README) — Release scripts executed.

### Used By / Referenced From
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
