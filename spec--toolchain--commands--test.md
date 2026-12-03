> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/test.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix test` — Project Test Suite Execution

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/workflow.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Builds and runs discovered `test_*` functions under the project's `test` profile (`TestRunner::test`).

### Synopsis
```bash
solix test [PATH] [-p, --profile <PROFILE>] [--filter <PATTERN>] [--pkg-dir <DIR>] [--no-verify] [--jit <off|tiered|eager>]
```
* **Defaults:** `PATH = .`, `--profile test`.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Project Builder](spec--compilation--bundling--project_builder) — Builds test profile artifacts.
- [Virtual Machine](spec--runtime--embedding--virtual_machine) — Executes test suite in VM.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
