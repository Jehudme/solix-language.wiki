> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/cli/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CLI Core Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies the root CLI command dispatcher, external process runner, telemetry reporter, and embedded toolchain asset materializer.

## CLI Core Modules

| Component | Focus |
| :--- | :--- |
| [Dispatcher](spec--toolchain--cli--dispatcher) | Root `clap` router, `--version` & bundled store check |
| [Process Runner](spec--toolchain--cli--process_runner) | Cross-platform executable discovery & hook spawning |
| [Telemetry](spec--toolchain--cli--telemetry) | `--time` & `--metrics` text/JSON formatting |
| [Embedded Assets](spec--toolchain--cli--embedded_assets) | Compile-time bundled `solixlib` & offline wiki assets |

---

## References

### Uses / Redirects To
- [CLI Argument Dispatcher (`cli.rs`, `main.rs`)](spec--toolchain--cli--dispatcher) — Parses `solix` CLI invocations via `clap`, prints `--version` cleanly, runs first-use bund
- [Subprocess Execution Helper (`process.rs`)](spec--toolchain--cli--process_runner) — Locates host binaries (`PATH` / standard install prefixes) via `find_executable_in_path` a
- [Compile & Run Telemetry Reporter (`telemetry.rs`)](spec--toolchain--cli--telemetry) — Formats `--time` and `--metrics [text|json]` reports (`CompileMetricsReport`, `RunMetricsR
- [Compile-Time Embedded Assets (`assets.rs`, `build.rs`)](spec--toolchain--cli--embedded_assets) — Embeds pre-built universal `solixlib` archives and staged offline HTML wiki portal bundles
- [Commands Index](spec--toolchain--commands--README) — Routed 19 subcommands.
- [Bundled Bootstrap](spec--toolchain--store--bundled_bootstrap) — Auto-bootstrapped embedded packages.
- [Wiki Generator](spec--toolchain--tools--wiki_generator) — Static HTML staged for embedding.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain domain.
- [Commands Index](spec--toolchain--commands--README) — Calls dispatcher & shared helpers.
- [Installation Guide](guide--01_installation) — `solix --version` verification.
