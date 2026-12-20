> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/spec/cicd/verification/dependabot_config.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Dependabot Update & Grouping Policy (`.github/dependabot.yml`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`.github/dependabot.yml`](https://github.com/Jehudme/solix-language/blob/v3.10.1/.github/dependabot.yml) |
| **Last Verified** | `2026-12-03` |

## Summary

The Dependabot configuration in [`.github/dependabot.yml`](https://github.com/Jehudme/solix-language/blob/v3.10.1/.github/dependabot.yml) governs automated dependency maintenance across Solix's three package ecosystems: Rust (`cargo`), CI automation (`github-actions`), and the VS Code extension (`npm` under `/editors/vscode`). Every ecosystem targets the `dev` integration branch on a weekly Monday schedule and enforces a mandatory 7-day release cooldown (`cooldown.default-days: 7`) so newly published upstream versions mature before pull requests are opened, reducing exposure to compromised or yanked releases.

To prevent pull-request churn and avoid split-version conflicts across tightly coupled crates or actions, Dependabot consolidates related packages into named update groups and caps concurrent open pull requests per ecosystem. Pull requests opened under this policy carry standardized priority and governance labels (`dependencies`, `P2`, and `sensitive` for Cargo and GitHub Actions) and conventional commit prefixes (`chore(deps)` or `ci(deps)`), allowing downstream automation in [Dependabot Auto-Merge](spec--cicd--workflows--dependabot_auto_merge) and the [Code-to-Doc Sync & `GL-0011` Gate](spec--cicd--verification--doc_sync_gate) to classify, exempt, and merge routine bumps cleanly.

> [!NOTE]
> Because `dev` enforces `strict_required_status_checks_policy`, Dependabot pull requests that touch only lockfiles, dependency tables, or 40-character action SHAs are automatically exempted from documentation-sync requirements by `is_pure_dependency_bump_diff` in [doc_sync_gate.md](spec--cicd--verification--doc_sync_gate).

## Ecosystem Schedules, Cooldowns, and Concurrency Limits

All three update blocks in `.github/dependabot.yml` use schema `version: 2`, target `dev`, run weekly on Monday, and enforce a 7-day release cooldown so upstream regressions or advisories surface before CI evaluates an update.

```yaml
version: 2
updates:
  - package-ecosystem: "cargo"
    directory: "/"
    target-branch: "dev"
    cooldown:
      default-days: 7
    schedule:
      interval: "weekly"
      day: "monday"
    open-pull-requests-limit: 10
    ignore:
      - dependency-name: "bincode"
        versions: [">= 2.0.0"]
```

The `cargo` ecosystem monitors `/` with `open-pull-requests-limit: 10`, `github-actions` monitors `/` with `open-pull-requests-limit: 5`, and `npm` scopes to `/editors/vscode` with `open-pull-requests-limit: 5`.

> [!IMPORTANT]
> Targeting `dev` rather than `master` ensures every dependency update passes the full [CI Workflow](spec--cicd--workflows--ci) and soaks on the integration branch before reaching a production release train.

## Grouping, Exclusions, and Supply-Chain Labeling

Dependabot groups related packages into atomic pull requests so coupled interfaces upgrade together rather than failing individual builds:

| Ecosystem | Directory | Group Name | Matched Patterns | Commit Prefix | Labels |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `cargo` | `/` | `cranelift` | `cranelift*` | `chore(deps)` | `dependencies`, `sensitive`, `P2` |
| `cargo` | `/` | `clap` | `clap*` | `chore(deps)` | `dependencies`, `sensitive`, `P2` |
| `cargo` | `/` | `serde` | `serde*` | `chore(deps)` | `dependencies`, `sensitive`, `P2` |
| `github-actions` | `/` | `codeql-action` | `github/codeql-action*` | `ci(deps)` | `dependencies`, `sensitive`, `P2` |
| `github-actions` | `/` | `actions-core` | `actions/*` | `ci(deps)` | `dependencies`, `sensitive`, `P2` |
| `github-actions` | `/` | `security-tools` | `zizmorcore/*`, `rhysd/*`, `EmbarkStudios/*`, `rustsec/*` | `ci(deps)` | `dependencies`, `sensitive`, `P2` |
| `npm` | `/editors/vscode` | `vscode-lsp-client` | `vscode-languageclient*`, `vscode-languageserver*` | `chore(deps)` | `dependencies`, `P2` |
| `npm` | `/editors/vscode` | `typescript-and-types` | `typescript`, `@types/*` | `chore(deps)` | `dependencies`, `P2` |

In the `cargo` ecosystem, `bincode` versions `>= 2.0.0` are explicitly ignored (`ignore: [{dependency-name: "bincode", versions: [">= 2.0.0"]}]`) to prevent major-version serialization breakage across bytecode and metadata codecs. Cargo and GitHub Actions updates are tagged with `sensitive` in addition to `dependencies` and `P2`, matching the supply-chain and CI-workflow risk tiers audited by the [Non-Blocking CODEOWNERS Risk Auditor](spec--cicd--verification--pr_risk_audit).

> [!CAUTION]
> When Dependabot updates `github-actions` workflows, `zizmor` and `doc_sync_check.py` require action references to remain pinned to full 40-character commit SHAs rather than mutable tags.

---

## References

### Uses / Redirects To
- [Verification Index](spec--cicd--verification--README) — Parent verification category overview indexing all CI gates and dependency policies.
- [Code-to-Doc Sync & `GL-0011` Gate](spec--cicd--verification--doc_sync_gate) — Explains how `is_pure_dependency_bump_diff` exempts pure Dependabot lockfile, manifest, and 40-char action SHA bumps from `GL-0013` doc-sync failures.
- [Non-Blocking CODEOWNERS Risk Auditor](spec--cicd--verification--pr_risk_audit) — Explains how Cargo and `.github/` modifications map to `supply-chain` and `ci-workflow` risk tiers and the `sensitive` label.

### Used By / Referenced From
- [Verification Index](spec--cicd--verification--README) — Lists Dependabot configuration as part of the repository's automated verification and governance surface.
- [Dependabot Auto-Merge](spec--cicd--workflows--dependabot_auto_merge) — Consumes pull requests opened under this configuration and merges eligible updates once CI gates pass.
- [CI Workflow](spec--cicd--workflows--ci) — Runs all required verification checks against Dependabot pull requests targeting `dev`.
