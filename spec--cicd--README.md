> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CICD Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`.github/`](../../../../.github/), [`scripts/`](../../../../scripts/) |
| **Last Verified** | `2026-12-03` |

## Summary
Indexes all GitHub Actions workflows, CI security & documentation gates, performance benchmark runners, and automated release/publishing scripts.

## CICD Domains

| Group | Scope | Link |
| :--- | :--- | :--- |
| **Workflows** | `ci.yml`, `dev-release.yml`, `release.yml`, `pr-discussion-sync.yml`, `dependabot-auto-merge.yml` & `solix-setup` | [workflows/README.md](spec--cicd--workflows--README) |
| **Verification** | Path gating, risk audit, doc/link/sync verifiers, coverage, FFI/stdlib/CLI test runners & Dependabot | [verification/README.md](spec--cicd--verification--README) |
| **Benchmarks** | Cross-language & self-comparison benchmark harness, workloads & Markdown reporters | [benchmarks/README.md](spec--cicd--benchmarks--README) |
| **Publishing** | Default library Docker builds, bundle merger, version bump, release train, notes, HTML portal & wiki sync | [publishing/README.md](spec--cicd--publishing--README) |

---

## References

### Uses / Redirects To
- [Workflows Index](spec--cicd--workflows--README) — All GitHub Actions workflows & shared setup action.
- [Verification Index](spec--cicd--verification--README) — CI gates, auditors & Python test runners.
- [Benchmarks Index](spec--cicd--benchmarks--README) — Cross-language & PR performance benchmarks.
- [Publishing Index](spec--cicd--publishing--README) — Build, release & documentation site publishing scripts.
- [Engineering Guidelines](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/README.md) — Contributor governance rules (`GL-0001`–`GL-0014`).

### Used By / Referenced From
- [CICD Architecture](architecture--cicd) — Parent domain architecture.
- [Specifications Hub](spec--README) — Top-level specifications tree.
- [Workflows Index](spec--cicd--workflows--README) — Child group.
- [Verification Index](spec--cicd--verification--README) — Child group.
- [Benchmarks Index](spec--cicd--benchmarks--README) — Child group.
- [Publishing Index](spec--cicd--publishing--README) — Child group.
