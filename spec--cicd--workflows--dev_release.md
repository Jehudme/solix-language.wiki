> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/workflows/dev_release.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Rolling Dev Pre-Release Workflow (`dev-release.yml`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | `.github/workflows/dev-release.yml` |
| **Last Verified** | `2026-12-03` |

## Summary
Executes on `push` to `dev` (and `workflow_dispatch`): builds toolchain binaries & bundled `solixlib`, runs telemetry/benchmarks/coverage, generates UTC timestamp & merge PR header via `assemble_dev_release_notes.py`, and force-updates rolling `dev` tag & pre-release.

> [!IMPORTANT]
> Third-party actions **MUST** pin full 40-character commit SHAs alongside exact version comments (`# vX.Y.Z`) enforced by `zizmor` and `GL-0014`.

## Trigger, Permissions & Execution Contract
* Executes on `push` to `dev` (and `workflow_dispatch`): builds toolchain binaries & bundled `solixlib`, runs telemetry/benchmarks/coverage, generates UTC timestamp & merge PR header via `assemble_dev_release_notes.py`, and force-updates rolling `dev` tag & pre-release.

---

## References

### Uses / Redirects To
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
- [Verification Index](spec--cicd--verification--README) — CI gates executed.
- [Publishing Index](spec--cicd--publishing--README) — Release scripts executed.

### Used By / Referenced From
- [Workflows Index](spec--cicd--workflows--README) — Parent workflows group.
