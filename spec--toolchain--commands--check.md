> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/check.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix check` — Semantic & Dependency Verification

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/compile.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Executes `CompilationPipeline::check()` (`DependencyResolution` -> `Lexer` -> `Parser` -> `Binder`) over a project profile without emitting bytecode containers.

### Synopsis
```bash
solix check [PATH] [-p, --profile <PROFILE>] [--pkg-dir <DIR>] [--no-verify]
```
* **Defaults:** `PATH = .`, `--profile debug`. `--no-verify` (`--ignore-checksum`) skips SHA-256 verification.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Pipeline Index](spec--compilation--pipeline--README) — Runs semantic check pipeline.
- [Binder Index](spec--compilation--pipeline--binder--README) — Full semantic validation passes.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
