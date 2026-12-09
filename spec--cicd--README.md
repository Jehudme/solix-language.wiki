> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/cicd/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CICD Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`.github/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/.github), [`scripts/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/scripts) |
| **Last Verified** | `2026-12-03` |

## Summary

The CICD specification tree defines the normative contracts governing continuous integration, supply-chain security, automated dependency maintenance, performance benchmarking, and release engineering across the Solix repository. Rather than treating automation scripts and GitHub Actions YAML files as opaque operational glue, this domain specifies every trigger condition, permission boundary, artifact handoff, and verification gate so contributors and maintainers can trace how source changes are validated on `dev` and promoted to `master`.

At the top layer, the [Workflows Group](spec--cicd--workflows--README) orchestrates runner topologies, concurrency policies, 40-character commit SHA pinning, and protected secret usage across five repository workflows and the shared composite setup action. Those workflows delegate substantive validation, measurement, and artifact assembly to modular Python and Rust tooling documented in the [Verification Group](spec--cicd--verification--README), the [Benchmarks Group](spec--cicd--benchmarks--README), and the [Publishing Group](spec--cicd--publishing--README).

> [!NOTE]
> For the end-to-end architectural narrative explaining how branch protection, `zizmor` supply-chain hardening, strict status check policies, and release promotion fit together, read the [CICD Architecture](architecture--cicd) monograph alongside [PR & Release Governance (`GL-0014`)](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/guidelines/pr-and-release-governance.md).

Across every category below, each specification adheres to the single-subject, prose-first, and zero-drift invariants established in [Common Documentation Standard (`GL-0010`)](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/guidelines/authoring-docs.md) and the CICD ruleset in [Architecture & Specification Schemas (`GL-0005`)](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/guidelines/authoring-specs.md).

## CICD Domains

The repository divides CICD specifications into four functional groups mirroring the separation between GitHub Actions orchestration and the underlying Python/Rust execution scripts under `scripts/`.

| Group | Scope | Link |
| :--- | :--- | :--- |
| **Workflows** | `ci.yml`, `dev-release.yml`, `release.yml`, `pr-discussion-sync.yml`, `dependabot-auto-merge.yml`, and `.github/actions/solix-setup` | [workflows/README.md](spec--cicd--workflows--README) |
| **Verification** | Path gating, sensitive-path risk audit, doc/link/sync verifiers, `cargo-llvm-cov` gate, FFI/stdlib/CLI test runners, and Dependabot configuration | [verification/README.md](spec--cicd--verification--README) |
| **Benchmarks** | Cross-language and same-host A/B benchmark harness, workload definitions, and Markdown comparison reporters | [benchmarks/README.md](spec--cicd--benchmarks--README) |
| **Publishing** | Universal bundled library builds, bundle merging, SemVer bumping, release train orchestration, release notes, HTML docs portal, and GitHub Wiki sync | [publishing/README.md](spec--cicd--publishing--README) |

---

## References

### Uses / Redirects To
- [Workflows Index](spec--cicd--workflows--README) — Indexes all GitHub Actions workflows, trigger contracts, permission models, and the shared composite setup action.
- [Verification Index](spec--cicd--verification--README) — Indexes all CI verification gates, risk auditors, and Python end-to-end test runners invoked by workflows.
- [Benchmarks Index](spec--cicd--benchmarks--README) — Indexes the performance benchmark harness, workload suite, and PR/release comparison reporters.
- [Publishing Index](spec--cicd--publishing--README) — Indexes build, packaging, release train, documentation portal, and wiki synchronization scripts.
- [Engineering Guidelines](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/guidelines/README.md) — Governs contributor rules (`GL-0001`–`GL-0014`), including CI security and release promotion policies.

### Used By / Referenced From
- [CICD Architecture](architecture--cicd) — Delegates concrete workflow, verification, benchmark, and publishing contracts to this specification tree.
- [Specifications Hub](spec--README) — Routes readers from the top-level specification catalog into the CICD domain.
- [Workflows Index](spec--cicd--workflows--README) — Child specification group covering `.github/workflows/` and `.github/actions/`.
- [Verification Index](spec--cicd--verification--README) — Child specification group covering `scripts/ci/` and `scripts/tests/`.
- [Benchmarks Index](spec--cicd--benchmarks--README) — Child specification group covering `scripts/bench/`.
- [Publishing Index](spec--cicd--publishing--README) — Child specification group covering `scripts/release/` and `scripts/docs/`.
