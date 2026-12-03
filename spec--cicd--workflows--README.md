> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/workflows/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# GitHub Actions Workflows Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`.github/workflows/`](../../../../../.github/workflows/), [`.github/actions/`](../../../../../.github/actions/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies all repository workflows, triggers, secrets, permissions, and shared composite actions.

## Workflows

- [Continuous Integration Workflow (`ci.yml`)](spec--cicd--workflows--ci) — `pull_request` -> `dev`, `push` -> `dev`/`master`, weekly cron, & `workflow_dispatch`. Stages: path detection 
- [Composite Setup Action (`.github/actions/solix-setup`)](spec--cicd--workflows--solix_setup) — Reusable composite action configuring Rust toolchain, `Swatinem/rust-cache`, Python 3.12, Node.js, prebuilt CI
- [Rolling Dev Pre-Release Workflow (`dev-release.yml`)](spec--cicd--workflows--dev_release) — Executes on `push` to `dev` (and `workflow_dispatch`): builds toolchain binaries & bundled `solixlib`, runs te
- [Production Release Workflow (`release.yml`)](spec--cicd--workflows--production_release) — Maintainer-dispatched release pipeline promoting `dev -> master`: validates SemVer, runs cargo/project version
- [Fork PR Discussion Sync Workflow (`pr-discussion-sync.yml`)](spec--cicd--workflows--pr_discussion_sync) — Triggers on `workflow_run` completion of `Solix Continuous Integration` for external fork PRs (`head_repositor
- [Dependabot Auto-Merge & Rebase Workflow (`dependabot-auto-merge.yml`)](spec--cicd--workflows--dependabot_auto_merge) — Triggers on `workflow_run` (`Solix Continuous Integration`), `push` (`dev`), and `workflow_dispatch` (avoiding

---

## References

### Uses / Redirects To
- [Continuous Integration Workflow (`ci.yml`)](spec--cicd--workflows--ci) — `pull_request` -> `dev`, `push` -> `dev`/`master`, weekly cron, & `workflow_dispatch`. Sta
- [Composite Setup Action (`.github/actions/solix-setup`)](spec--cicd--workflows--solix_setup) — Reusable composite action configuring Rust toolchain, `Swatinem/rust-cache`, Python 3.12, 
- [Rolling Dev Pre-Release Workflow (`dev-release.yml`)](spec--cicd--workflows--dev_release) — Executes on `push` to `dev` (and `workflow_dispatch`): builds toolchain binaries & bundled
- [Production Release Workflow (`release.yml`)](spec--cicd--workflows--production_release) — Maintainer-dispatched release pipeline promoting `dev -> master`: validates SemVer, runs c
- [Fork PR Discussion Sync Workflow (`pr-discussion-sync.yml`)](spec--cicd--workflows--pr_discussion_sync) — Triggers on `workflow_run` completion of `Solix Continuous Integration` for external fork 
- [Dependabot Auto-Merge & Rebase Workflow (`dependabot-auto-merge.yml`)](spec--cicd--workflows--dependabot_auto_merge) — Triggers on `workflow_run` (`Solix Continuous Integration`), `push` (`dev`), and `workflow
- [PR & Release Governance](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/pr-and-release-governance.md) — Normative `GL-0014` CI policy.
- [Branching Conventions](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/branching-conventions.md) — `dev -> master` topology.

### Used By / Referenced From
- [CICD Index](spec--cicd--README) — Parent CICD tree.
- [Verification Index](spec--cicd--verification--README) — Gates invoked by workflows.
- [Benchmarks Index](spec--cicd--benchmarks--README) — Benchmark steps invoked by CI & Dev Release.
- [Publishing Index](spec--cicd--publishing--README) — Publishing steps invoked by Dev & Production Release.
