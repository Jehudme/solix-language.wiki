> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/runtime/errors/cycle_config.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Cycle Collector Configuration Diagnostic (`E0341`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/commands/run.rs`](../../../../../crates/solix-toolchain/src/commands/run.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies `E0341`, raised when cycle collector CLI options conflict or supply invalid thresholds/budgets.

| Code | Trigger | Remediation |
| :--- | :--- | :--- |
| **`E0341`** | Invalid `--cycle-threshold` (`0`) or `--cycle-budget-us` configuration passed to `solix run` / `solix test`. | Provide a strictly positive integer threshold or omit flag to use default cycle collector settings. |

---

## References

### Uses / Redirects To
- [Runtime Errors Index](spec--runtime--errors--README) — Parent runtime errors group.
- [Cycle Collector](spec--runtime--memory--cycle_collector) — Cycle threshold & budget enforcement.

### Used By / Referenced From
- [Runtime Errors Index](spec--runtime--errors--README) — Parent runtime errors group.
- [Toolchain Run Command](spec--toolchain--commands--run) — Validates cycle flags.
