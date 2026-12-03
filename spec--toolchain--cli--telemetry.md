> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/cli/telemetry.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compile & Run Telemetry Reporter (`telemetry.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/telemetry.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Formats `--time` and `--metrics [text|json]` reports (`CompileMetricsReport`, `RunMetricsReport`, `ProcessTelemetry`) covering compiler phase timings, bytecode sizes, instruction counts, JIT compilation metrics, and peak RSS.

## CLI Component Contract
* Formats `--time` and `--metrics [text|json]` reports (`CompileMetricsReport`, `RunMetricsReport`, `ProcessTelemetry`) covering compiler phase timings, bytecode sizes, instruction counts, JIT compilation metrics, and peak RSS.

---

## References

### Uses / Redirects To
- [CLI Core Index](spec--toolchain--cli--README) — Parent CLI core group.

### Used By / Referenced From
- [CLI Core Index](spec--toolchain--cli--README) — Parent CLI core group.
