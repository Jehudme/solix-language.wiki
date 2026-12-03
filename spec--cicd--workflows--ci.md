> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/workflows/ci.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Continuous Integration Workflow (`ci.yml`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `.github/workflows/ci.yml` |
| **Last Verified** | `2026-12-03` |

## Summary
`pull_request` -> `dev`, `push` -> `dev`/`master`, weekly cron, & `workflow_dispatch`. Stages: path detection -> `lint-and-docs` (`fmt`, `clippy`, `actionlint`, `zizmor`, doc gates) + `security-audit` (`cargo-deny`, `cargo-audit`, `CodeQL`) -> cross-OS `test-matrix` + VS Code + CLI/FFI/stdlib suites -> `coverage` -> `pr-benchmark` (sticky comment `<!-- solix-pr-benchmark -->`).

> [!IMPORTANT]
> Third-party actions **MUST** pin full 40-character commit SHAs alongside exact version comments (`# vX.Y.Z`) enforced by `zizmor` and `GL-0014`.

## Trigger, Permissions & Execution Contract
* `pull_request` -> `dev`, `push` -> `dev`/`master`, weekly cron, & `workflow_dispatch`. Stages: path detection -> `lint-and-docs` (`fmt`, `clippy`, `actionlint`, `zizmor`, doc gates) + `security-audit` (`cargo-deny`, `cargo-audit`, `CodeQL`) -> cross-OS `test-matrix` + VS Code + CLI/FFI/stdlib suites -> `coverage` -> `pr-benchmark` (sticky comment `<!-- solix-pr-benchmark -->`).

---

## References

### Uses / Redirects To
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
- [Verification Index](spec--cicd--verification--README) — CI gates executed.
- [Publishing Index](spec--cicd--publishing--README) — Release scripts executed.

### Used By / Referenced From
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
