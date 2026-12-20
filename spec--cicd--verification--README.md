> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/spec/cicd/verification/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CI Verification & Governance Scripts Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`scripts/ci/`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci), [`scripts/tests/`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/tests), [`.github/dependabot.yml`](https://github.com/Jehudme/solix-language/blob/v3.10.1/.github/dependabot.yml) |
| **Last Verified** | `2026-12-03` |

## Summary

The CI verification and governance subsystem enforces Solix's automated quality, security, and documentation-parity invariants across every pull request, push to `dev`, and scheduled dependency update. Rather than embedding complex diff-analysis, parity-checking, and test-recovery logic inside inline YAML shell blocks, the [CI Workflow](spec--cicd--workflows--ci) delegates each gate to standalone, unit-tested Python scripts under [`scripts/ci/`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci) and [`scripts/tests/`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/tests), paired with declarative dependency scheduling in [`.github/dependabot.yml`](https://github.com/Jehudme/solix-language/blob/v3.10.1/.github/dependabot.yml). This separation keeps workflow definitions concise, allows contributors to run the exact same verification gates locally before pushing, and enables deterministic regression testing via the [Governance & Docs Unit Tests](spec--cicd--verification--governance_tests).

Execution across a pull request follows a staged gating pipeline designed to balance thoroughness with fast feedback. At the outset, the [Changed Subsystem Detector](spec--cicd--verification--subsystem_detection) inspects the git diff against `origin/dev` to emit boolean flags (`docs_only`, `benchmarks_needed`, `has_crates`, `has_libraries`, `has_vscode`) so documentation-only changes bypass heavy Rust compilation and benchmark runs cleanly. Concurrently, the [Non-Blocking CODEOWNERS Risk Auditor](spec--cicd--verification--pr_risk_audit) classifies modified paths into governance risk tiers and applies the `sensitive` label without blocking valid contributions, while documentation gates—comprising the [Code-to-Doc Sync & `GL-0011` Gate](spec--cicd--verification--doc_sync_gate), [Comprehensive Documentation Verifier](spec--cicd--verification--doc_verification), and [Relative Link Integrity Auditor](spec--cicd--verification--doc_link_audit)—validate that code changes stay synchronized with specifications and that every cross-reference resolves on disk.

> [!NOTE]
> For the overarching workflow orchestration that invokes these gates—including job concurrency, `strict_required_status_checks_policy` handling, and artifact retention—consult the [CI Workflow](spec--cicd--workflows--ci) and the [CICD Architecture](architecture--cicd).

When code subsystems are dirty, downstream execution gates verify runtime and toolchain correctness before merge. Native interop is exercised end-to-end by the [Native FFI End-to-End Test Runner](spec--cicd--verification--ffi_runner), project scaffolding and CLI workflows are driven by the [CLI Lifecycle Test Matrix](spec--cicd--verification--cli_lifecycle_runner), and crate-level test coverage is aggregated into sticky PR reports by the [Code Coverage Floor & Summary](spec--cicd--verification--coverage_gate). Automated dependency maintenance operates under the [Dependabot Update & Grouping Policy](spec--cicd--verification--dependabot_config), whose pull requests are explicitly accommodated by dependency-bump exemptions in the doc-sync gate and processed by the [Dependabot Auto-Merge](spec--cicd--workflows--dependabot_auto_merge) workflow.

> [!IMPORTANT]
> Any modification to scripts under `scripts/ci/` or `scripts/docs/` triggers the `Governance & Offline Docs Scripts` rule in the `GL-0013` Trigger Matrix enforced by [doc_sync_gate.md](spec--cicd--verification--doc_sync_gate), requiring synchronized updates to this directory or its companion governance guidelines.

## Verification Gates Index

The table below indexes all eleven leaf specifications in the verification category, mapping each document to its backing source file and primary enforcement role.

| Specification | Backing Source | Primary Enforcement Role |
| :--- | :--- | :--- |
| [Changed Subsystem Detector](spec--cicd--verification--subsystem_detection) | [`detect_changed_subsystems.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci/detect_changed_subsystems.py) | Computes PR dirty flags (`docs_only`, `benchmarks_needed`, crate/library/VS Code scopes) against `origin/dev`. |
| [Non-Blocking CODEOWNERS Risk Auditor](spec--cicd--verification--pr_risk_audit) | [`pr_risk_audit.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci/pr_risk_audit.py) | Classifies sensitive-path diffs into risk tiers, emits annotations and sticky advisories, and always exits `0`. |
| [Code-to-Doc Sync & `GL-0011` Gate](spec--cicd--verification--doc_sync_gate) | [`doc_sync_check.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci/doc_sync_check.py) | Enforces the `GL-0013` Trigger Matrix, exempts pure dependency/action SHA bumps, and bans single-letter variables. |
| [Comprehensive Documentation Verifier](spec--cicd--verification--doc_verification) | [`verify_docs.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci/verify_docs.py) | Audits CLI subcommands, `--long` flags, manifest sections, error-code parity, FFI symbols, and `GL-0010` headers. |
| [Relative Link Integrity Auditor](spec--cicd--verification--doc_link_audit) | [`verify_doc_links.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci/verify_doc_links.py) | Scans all Markdown files under `docs/` outside fenced code blocks to guarantee zero dangling local links. |
| [Code Coverage Floor & Summary](spec--cicd--verification--coverage_gate) | [`render_coverage_summary.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/ci/render_coverage_summary.py) | Formats `cargo-llvm-cov` per-crate metrics into sticky PR comments and enforces coverage floors. |
| [Native FFI End-to-End Test Runner](spec--cicd--verification--ffi_runner) | [`run_ffi_suite.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/tests/run_ffi_suite.py) | Compiles and executes C (`solix_ffi.h`), C++, and Rust (`solix-ffi`) FFI test targets and examples. |
| [CLI Lifecycle Test Matrix](spec--cicd--verification--cli_lifecycle_runner) | [`test_cli_lifecycle_matrix.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/tests/test_cli_lifecycle_matrix.py) | Drives end-to-end `solix` CLI project creation, dependency resolution, compilation, and execution. |
| [Governance & Docs Unit Tests](spec--cicd--verification--governance_tests) | [`test_governance_and_docs.py`](https://github.com/Jehudme/solix-language/blob/v3.10.1/scripts/tests/test_governance_and_docs.py) | Python `unittest` suite validating `verify_docs`, `doc_sync_check` exemptions, and release/doc scripts. |
| [Dependabot Update & Grouping Policy](spec--cicd--verification--dependabot_config) | [`.github/dependabot.yml`](https://github.com/Jehudme/solix-language/blob/v3.10.1/.github/dependabot.yml) | Configures weekly Cargo and GitHub Actions dependency PRs targeting `dev`. |

### Rust Crate Test Split
Single-crate unit and diagnostic suites live directly inside their owning crates (`crates/solix-compilation/tests/` and `crates/solix-runtime/tests/`), whereas `crates/solix-tests/tests/` is reserved exclusively for cross-crate compile-to-run E2E, concurrency, `.slxp` consumer integration, backward-compatibility golden `.slxb` & forward-rejection checks (`compat_tests.rs` + [Backward Compatibility Spec](spec--compatibility)), the Cartesian Type x Operator x 4-Way Matrix (`cartesian_matrix_tests.rs`), and the conformance + deterministic 4-way differential fuzz suite (`conformance_and_differential_fuzz_tests.rs`). In CI, the `solixlib-compat` job in `.github/workflows/ci.yml` additionally executes published historical `solix-*-test.slxp` releases from `Jehudme/solix-standart` under both `--jit off` and `--jit tiered`.

---

## References

### Uses / Redirects To
- [Changed Subsystem Detector](spec--cicd--verification--subsystem_detection) — Specifies diff-based subsystem classification (`docs_only`, `benchmarks_needed`, and dirty flags) used by CI job conditionals.
- [Non-Blocking CODEOWNERS Risk Auditor](spec--cicd--verification--pr_risk_audit) — Specifies non-blocking sensitive-path risk tiering, label management, and advisory reporting.
- [Code-to-Doc Sync & `GL-0011` Gate](spec--cicd--verification--doc_sync_gate) — Specifies `GL-0013` Trigger Matrix enforcement, pure dependency bump exemptions, and `GL-0011` code-block hygiene.
- [Comprehensive Documentation Verifier](spec--cicd--verification--doc_verification) — Specifies codebase-to-documentation parity checks for CLI commands, flags, manifests, diagnostics, and FFI symbols.
- [Relative Link Integrity Auditor](spec--cicd--verification--doc_link_audit) — Specifies standalone Markdown link resolution checks across `docs/`.
- [Code Coverage Floor & Summary](spec--cicd--verification--coverage_gate) — Specifies `cargo-llvm-cov` metric rendering and coverage floor enforcement.
- [Native FFI End-to-End Test Runner](spec--cicd--verification--ffi_runner) — Specifies C, C++, and Rust FFI compilation and execution checks.
- [CLI Lifecycle Test Matrix](spec--cicd--verification--cli_lifecycle_runner) — Specifies end-to-end CLI project lifecycle and scaffolding tests.
- [Governance & Docs Unit Tests](spec--cicd--verification--governance_tests) — Specifies Python `unittest` coverage for CI governance and documentation scripts.
- [Dependabot Update & Grouping Policy](spec--cicd--verification--dependabot_config) — Specifies weekly dependency update ecosystems, cooldowns, grouping rules, and labels.
- [Doc Update Protocol](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/guidelines/documentation-update-protocol.md) — Defines the normative `GL-0013` synchronization policy enforced by `doc_sync_check.py`.
- [Authoring Docs](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/guidelines/authoring-docs.md) — Defines the `GL-0010` header, prose, and reference standards verified by `verify_docs.py`.
- [Authoring Specs](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/guidelines/authoring-specs.md) — Defines the `GL-0005` per-architecture specification ruleset.

### Used By / Referenced From
- [CICD Index](spec--cicd--README) — Parent CICD specification directory aggregating workflows, verification, benchmarks, and publishing.
- [CICD Architecture](architecture--cicd) — Top-level architecture monograph routing to verification gates and governance scripts.
- [CI Workflow](spec--cicd--workflows--ci) — Primary pull-request and push workflow invoking all automated verification gates.
- [Dependabot Auto-Merge](spec--cicd--workflows--dependabot_auto_merge) — Automated merge workflow waiting on green CI verification gates for Dependabot PRs.
