> **Documentation Snapshot:** Published for **Solix v3.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/spec/cicd/workflows/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# GitHub Actions Workflows Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`.github/workflows/`](https://github.com/Jehudme/solix-language/blob/v3.7.0/.github/workflows), [`.github/actions/`](https://github.com/Jehudme/solix-language/blob/v3.7.0/.github/actions) |
| **Last Verified** | `2026-12-03` |

## Summary

This category specifies the five GitHub Actions workflows and one composite setup action that automate Solix validation, dependency maintenance, rolling nightly builds, and production releases. Every workflow operates under a least-privilege security posture: top-level `permissions:` default to `contents: read`, write scopes are granted only to the specific jobs that mutate PR comments, security events, tags, or branches, and all third-party actions are pinned to immutable 40-character commit SHAs enforced by `zizmor`.

The orchestration topology separates untrusted pull request execution from privileged repository mutations. Primary validation runs in [Continuous Integration Workflow (`ci.yml`)](spec--cicd--workflows--ci) using the shared [Composite Setup Action (`solix-setup`)](spec--cicd--workflows--solix_setup) to provision Rust, Cargo caches, Python, Node.js, and bundled libraries. Because external fork pull requests execute with read-only tokens, [Fork PR Discussion Sync Workflow (`pr-discussion-sync.yml`)](spec--cicd--workflows--pr_discussion_sync) bridges the privilege gap via `workflow_run` to publish sticky risk, coverage, and benchmark reports. Similarly, [Dependabot Auto-Merge Workflow (`dependabot-auto-merge.yml`)](spec--cicd--workflows--dependabot_auto_merge) uses `workflow_run` and `secrets.RELEASE_TOKEN` to approve, rebase, and auto-merge dependency updates safely without exposing `pull_request_target`.

> [!IMPORTANT]
> Production promotion follows a strict `dev -> master` topology defined in [Branching Conventions](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/guidelines/branching-conventions.md). Continuous integration gates changes into `dev`, [Rolling Dev Pre-Release Workflow (`dev-release.yml`)](spec--cicd--workflows--dev_release) publishes nightly snapshots on every push to `dev`, and [Production Release Workflow (`release.yml`)](spec--cicd--workflows--production_release) promotes verified `dev` commits to `master` with immutable SemVer tags and crates.io releases.

## Workflows

The diagram below summarizes how pull requests, `dev` trunk merges, and manual maintainer dispatches flow across the five workflows and the shared `solix-setup` action.

```mermaid
flowchart LR
    PR["PR targeting dev"] --> CI["ci.yml"]
    CI -->|"workflow_run (fork PR)"| SYNC["pr-discussion-sync.yml"]
    CI -->|"workflow_run (Dependabot)"| DEP["dependabot-auto-merge.yml"]
    DEV["push to dev"] --> DEP
    DEV --> DEVREL["dev-release.yml"]
    DISP["workflow_dispatch"] --> REL["release.yml (dev -> master)"]
    SETUP["solix-setup action"] -.-> CI
    SETUP -.-> DEVREL
    SETUP -.-> REL
```

The table below indexes every workflow and composite action specification in this directory, along with its primary trigger surface and operational scope.

| Subject | Source File | Primary Triggers & Operational Scope | Specification |
| :--- | :--- | :--- | :--- |
| **Continuous Integration** | `.github/workflows/ci.yml` | `pull_request` (`dev`), weekly `schedule`, `workflow_dispatch`; path gating, security/CodeQL, lint/docs, 3-OS test matrix, coverage, and PR benchmarks | [ci.md](spec--cicd--workflows--ci) |
| **Composite Setup Action** | `.github/actions/solix-setup/action.yml` | Composite action configuring Rust, `Swatinem/rust-cache`, Python 3.12, Node.js 22, and bundled `.slxp`/`.slxarc` caches | [solix_setup.md](spec--cicd--workflows--solix_setup) |
| **Rolling Dev Pre-Release** | `.github/workflows/dev-release.yml` | `push` (`dev`), `workflow_dispatch`; Linux release/debug builds, telemetry benchmarks, coverage, and rolling `dev` tag/pre-release update | [dev_release.md](spec--cicd--workflows--dev_release) |
| **Production Release** | `.github/workflows/release.yml` | `workflow_dispatch`; CI check verification, SemVer bump, `dev -> master` promotion, crates.io publish, `cargo-dist` installers, GitHub Release, Wiki sync, and `master -> dev` sync | [production_release.md](spec--cicd--workflows--production_release) |
| **Fork PR Discussion Sync** | `.github/workflows/pr-discussion-sync.yml` | `workflow_run` (`Solix Continuous Integration` completed); downloads fork PR artifacts and upserts sticky comments and `sensitive` labels | [pr_discussion_sync.md](spec--cicd--workflows--pr_discussion_sync) |
| **Dependabot Auto-Merge** | `.github/workflows/dependabot-auto-merge.yml` | `workflow_run` (`Solix Continuous Integration` completed), `push` (`dev`), `workflow_dispatch`; approves, arms `--auto --squash`, and rebases behind Dependabot PRs | [dependabot_auto_merge.md](spec--cicd--workflows--dependabot_auto_merge) |

---

## References

### Uses / Redirects To
- [Continuous Integration Workflow (`ci.yml`)](spec--cicd--workflows--ci) — Specifies the primary PR, scheduled, and manual validation DAG.
- [Composite Setup Action (`solix-setup`)](spec--cicd--workflows--solix_setup) — Specifies the shared composite environment and cache provisioning action.
- [Rolling Dev Pre-Release Workflow (`dev-release.yml`)](spec--cicd--workflows--dev_release) — Specifies the automated rolling `dev` pre-release pipeline.
- [Production Release Workflow (`release.yml`)](spec--cicd--workflows--production_release) — Specifies the maintainer-dispatched `dev -> master` production release pipeline.
- [Fork PR Discussion Sync Workflow (`pr-discussion-sync.yml`)](spec--cicd--workflows--pr_discussion_sync) — Specifies privileged `workflow_run` comment and label synchronization for fork PRs.
- [Dependabot Auto-Merge Workflow (`dependabot-auto-merge.yml`)](spec--cicd--workflows--dependabot_auto_merge) — Specifies `RELEASE_TOKEN`-authenticated approval, auto-merge arming, and branch updates for Dependabot PRs.
- [PR & Release Governance](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/guidelines/pr-and-release-governance.md) — Normative `GL-0014` policy governing CI gates, SHA pinning, and release promotion.
- [Branching Conventions](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/guidelines/branching-conventions.md) — Defines the `dev -> master` branch topology enforced by CI and release workflows.

### Used By / Referenced From
- [CICD Index](spec--cicd--README) — Parent CICD specification catalog.
- [Verification Index](spec--cicd--verification--README) — Documents the verification scripts invoked across `ci.yml` and `release.yml`.
- [Benchmarks Index](spec--cicd--benchmarks--README) — Documents the benchmark harness invoked by `ci.yml`, `dev-release.yml`, and `release.yml`.
- [Publishing Index](spec--cicd--publishing--README) — Documents the build, release train, docs portal, and wiki sync scripts invoked by `dev-release.yml` and `release.yml`.
