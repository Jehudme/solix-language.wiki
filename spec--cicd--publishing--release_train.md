> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/publishing/release_train.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Release Train Automator (`prepare_release_train.py`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `scripts/release/prepare_release_train.py` |
| **Last Verified** | `2026-12-03` |

## Summary
Calculates SemVer bump from `origin/master..HEAD` commits, synchronizes root/crate/VS Code/C/Rust FFI versions + `Cargo.lock` + `package-lock.json`, updates changelogs, and emits JSON metadata & PR summary.

## Publishing Contract
* Calculates SemVer bump from `origin/master..HEAD` commits, synchronizes root/crate/VS Code/C/Rust FFI versions + `Cargo.lock` + `package-lock.json`, updates changelogs, and emits JSON metadata & PR summary.

---

## References

### Uses / Redirects To
- [Publishing Index](spec--cicd--publishing--README) — Parent publishing group.

### Used By / Referenced From
- [Publishing Index](spec--cicd--publishing--README) — Parent publishing group.
