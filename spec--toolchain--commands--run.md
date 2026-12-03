> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/run.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix run` — Virtual Machine & JIT Execution

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/run.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Executes compiled `.slxb` binaries, `.slxp` packages (`solix run package`), or raw `.slx` source files (`solix run source`) inside the Solix Register VM.

### Synopsis
```bash
solix run [package|source] <TARGET> [OPTIONS] [-- <PROGRAM_ARGS>...]
```
### Flags (`run`, `run package`, `run source`)
* **Target & Linking:** `-l, --lib <PATH>`, `-e, --entry <SYMBOL>`, `-p, --profile <PROFILE>`, `--inline-threshold <N>` (`8`), `--pkg-dir <DIR>`, `--no-verify`.
* **VM, Memory & Cycle Collector:** `--heap-size <SIZE>` (`32MB`), `--max-stack <FRAMES>` (`1024`), `--cycle-collector <on|off|true|false|1|0>` (`on`), `--cycle-threshold <N>` (`1024`), `--cycle-budget-us <MICROSEC>`, `-v, --verbose`, `--safe`, `--jit <off|tiered|eager>`, `--metrics [text|json]`.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Runtime Options](spec--runtime--embedding--runtime_options) — Configures VM memory, JIT & cycle limits.
- [Virtual Machine](spec--runtime--embedding--virtual_machine) — VM startup, `@init` & execution.
- [Cycle Config Error](spec--runtime--errors--cycle_config) — `E0341` cycle flag validation.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
