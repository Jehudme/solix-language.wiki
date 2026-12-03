> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/architecture/cicd.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CICD Architecture

| Field | Value |
| :--- | :--- |
| **Tier** | Architecture |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`.github/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/.github), [`scripts/`](https://github.com/Jehudme/solix-language/blob/v3.4.0/scripts) |
| **Last Verified** | `2026-12-03` |

## Summary
The CICD Architecture governs Solix's automated verification, security auditing, cross-language performance telemetry, Dependabot automation, offline documentation site generation, rolling `dev` pre-releases, and production `dev -> master` release pipelines.

> [!IMPORTANT]
> Every pull request targets protected `dev` with strict up-to-date status checks (`Lint, Formatting & Documentation Gate`, `Security & Supply-Chain Audit`, `Test Matrix`), while production releases (`master` promotion, git tags, Cargo/VS Code/GitHub releases) run exclusively via on-demand [`release.yml`](https://github.com/Jehudme/solix-language/blob/v3.4.0/.github/workflows/release.yml).

---

## Automation Pipelines

```mermaid
flowchart LR
    PR["Pull Request -> dev"] --> Staged["ci.yml (Detect -> Lint/Docs -> Security -> Matrix -> Coverage -> Bench)"]
    PR --> SyncFork["pr-discussion-sync.yml (Fork Comments)"]
    DepPR["Dependabot PR"] --> AutoMerge["dependabot-auto-merge.yml (Approve / Rebase / Merge)"]
    DevPush["Push -> dev"] --> DevRel["dev-release.yml (Nightly Build + Notes)"]
    Maintainer["Maintainer Dispatch"] --> ProdRel["release.yml (dev -> master Release Train)"]
```

* **Workflows:** Continuous Integration (`ci.yml`), Rolling Dev Pre-Release (`dev-release.yml`), Production Release (`release.yml`), Fork Discussion Sync (`pr-discussion-sync.yml`), and Dependabot Auto-Merge (`dependabot-auto-merge.yml`) sharing `.github/actions/solix-setup`.
* **Verification & Security Gates:** Path-based subsystem detection, non-blocking `CODEOWNERS` risk auditing, drift/link/header/flag/FFI/error verification (`verify_docs.py`, `verify_doc_links.py`, `doc_sync_check.py`), `actionlint` + `zizmor` + `CodeQL` + `cargo-deny` + `cargo-audit`, 55% coverage floor, and end-to-end CLI/FFI/stdlib test runners.
* **Benchmarks & Publishing:** Cross-language & self-comparison telemetry harness (`solix_bench.py`), Docker multi-target `solixlib` builder (`build_default_libraries.py`), release notes assembler, release train automation, offline `solix wiki` HTML generator (`build_docs_site.py`), and GitHub Wiki sync (`sync_github_wiki.py`).

---

## References

### Uses / Redirects To
- [CICD Specifications Index](spec--cicd--README) — Entrypoint into workflow, verification, benchmark & publishing specs.
- [Engineering Guidelines Suite](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/README.md) — Commit, branching, testing, doc-audit & release governance rules (`GL-0001`–`GL-0014`).
- [Toolchain Architecture](architecture--toolchain) — Provides CLI, `solix wiki` portal assets, and VS Code extension artifacts.
- [Solixlib Architecture](architecture--solixlib) — Built cross-platform inside CI & release Docker builders.

### Used By / Referenced From
- [Architectures Index](architecture--README) — Top-level architecture hub.
- [CICD Specifications Index](spec--cicd--README) — Child specification tree.
- [PR & Release Governance](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/pr-and-release-governance.md) — Normative `GL-0014` CI/release policy.
