> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/cicd/verification/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CI Verification & Governance Scripts Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `cicd` |
| **Status** | Normative Reference |
| **Source Scope** | [`scripts/ci/`](../../../../../scripts/ci/), [`scripts/tests/`](../../../../../scripts/tests/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies automated CI gates auditing subsystem changes, documentation parity, code coverage, FFI suites, library tests, CLI workflows, and Dependabot configuration.

## Verification Gates

- [Changed Subsystem Detector (`detect_changed_subsystems.py`)](spec--cicd--verification--subsystem_detection) — Inspects PR file diffs against `origin/dev` to compute `docs_only`, `benchmarks_needed`, Rust/library/VS 
- [Non-Blocking CODEOWNERS Risk Auditor (`pr_risk_audit.py`)](spec--cicd--verification--pr_risk_audit) — Audits diffs against protected `.github/CODEOWNERS` paths, attaches/removes the `sensitive` label, emits 
- [Comprehensive Documentation Verifier (`verify_docs.py`)](spec--cicd--verification--doc_verification) — Verifies all active CLI subcommands (`cli.rs`), `--long` flag parity, deprecated terms (`DEPRECATED_TERMS
- [Relative Link Integrity Auditor (`verify_doc_links.py`)](spec--cicd--verification--doc_link_audit) — Audits every Markdown link across `README.md` and `docs/` outside fenced blocks to ensure zero dangling f
- [Code-to-Doc Sync & `GL-0011` Gate (`doc_sync_check.py`)](spec--cicd--verification--doc_sync_gate) — Enforces `GL-0013` Trigger Matrix synchronization across changed subsystems, exempts verified pure depend
- [Code Coverage Floor & Summary (`render_coverage_summary.py`)](spec--cicd--verification--coverage_gate) — Renders per-crate `cargo-llvm-cov` metrics (`Total`, `Executed`, `Missed`, `Coverage %`) into sticky PR c
- [Native FFI End-to-End Test Runner (`run_ffi_suite.py`)](spec--cicd--verification--ffi_runner) — Compiles C (`solix_ffi.h`), C++, and Rust (`solix-ffi`) FFI test targets + examples (`examples/ffi_dual_b
- [Standard Library Test Runner (`run_library_tests_with_recovery.py`)](spec--cicd--verification--library_test_runner) — Executes `solix test` across `libraries/` (including `solixlib`), recovering cleanly from stale bytecode 
- [CLI Lifecycle Test Matrix (`test_cli_lifecycle_matrix.py`, `test_scaffold.py`)](spec--cicd--verification--cli_lifecycle_runner) — Drives end-to-end `solix` CLI project creation (`new`, `init`), `add`, `check`, `compile`, `build`, `run`
- [Governance & Docs Unit Tests (`test_governance_and_docs.py`)](spec--cicd--verification--governance_tests) — Python `unittest` suite validating `verify_docs`, `doc_sync_check` dependency bump filters, `build_docs_s
- [Dependabot Update & Grouping Policy (`.github/dependabot.yml`)](spec--cicd--verification--dependabot_config) — Configures weekly Cargo, GitHub Actions, and npm (`editors/vscode`) dependency updates targeting `dev` wi

---

## References

### Uses / Redirects To
- [Changed Subsystem Detector (`detect_changed_subsystems.py`)](spec--cicd--verification--subsystem_detection) — Inspects PR file diffs against `origin/dev` to compute `docs_only`, `benchmarks_needed`, R
- [Non-Blocking CODEOWNERS Risk Auditor (`pr_risk_audit.py`)](spec--cicd--verification--pr_risk_audit) — Audits diffs against protected `.github/CODEOWNERS` paths, attaches/removes the `sensitive
- [Comprehensive Documentation Verifier (`verify_docs.py`)](spec--cicd--verification--doc_verification) — Verifies all active CLI subcommands (`cli.rs`), `--long` flag parity, deprecated terms (`D
- [Relative Link Integrity Auditor (`verify_doc_links.py`)](spec--cicd--verification--doc_link_audit) — Audits every Markdown link across `README.md` and `docs/` outside fenced blocks to ensure 
- [Code-to-Doc Sync & `GL-0011` Gate (`doc_sync_check.py`)](spec--cicd--verification--doc_sync_gate) — Enforces `GL-0013` Trigger Matrix synchronization across changed subsystems, exempts verif
- [Code Coverage Floor & Summary (`render_coverage_summary.py`)](spec--cicd--verification--coverage_gate) — Renders per-crate `cargo-llvm-cov` metrics (`Total`, `Executed`, `Missed`, `Coverage %`) i
- [Native FFI End-to-End Test Runner (`run_ffi_suite.py`)](spec--cicd--verification--ffi_runner) — Compiles C (`solix_ffi.h`), C++, and Rust (`solix-ffi`) FFI test targets + examples (`exam
- [Standard Library Test Runner (`run_library_tests_with_recovery.py`)](spec--cicd--verification--library_test_runner) — Executes `solix test` across `libraries/` (including `solixlib`), recovering cleanly from 
- [CLI Lifecycle Test Matrix (`test_cli_lifecycle_matrix.py`, `test_scaffold.py`)](spec--cicd--verification--cli_lifecycle_runner) — Drives end-to-end `solix` CLI project creation (`new`, `init`), `add`, `check`, `compile`,
- [Governance & Docs Unit Tests (`test_governance_and_docs.py`)](spec--cicd--verification--governance_tests) — Python `unittest` suite validating `verify_docs`, `doc_sync_check` dependency bump filters
- [Dependabot Update & Grouping Policy (`.github/dependabot.yml`)](spec--cicd--verification--dependabot_config) — Configures weekly Cargo, GitHub Actions, and npm (`editors/vscode`) dependency updates tar
- [Doc Update Protocol](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/documentation-update-protocol.md) — `GL-0013` enforcement rules.
- [Authoring Docs](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/authoring-docs.md) — `GL-0010` header & link standard.
- [Authoring Specs](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guidelines/authoring-specs.md) — `GL-0005` per-architecture rules.

### Used By / Referenced From
- [CICD Index](spec--cicd--README) — Parent CICD tree.
- [CI Workflow](spec--cicd--workflows--ci) — Runs all verification gates.
- [Dependabot Auto-Merge](spec--cicd--workflows--dependabot_auto_merge) — Waits on green CI gates.
