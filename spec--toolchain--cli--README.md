> **Documentation Snapshot:** Published for **Solix v3.5.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.5.0/docs/spec/toolchain/cli/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CLI Core Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/main.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-toolchain/src/main.rs), [`crates/solix-toolchain/src/lib.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-toolchain/src/lib.rs), [`crates/solix-toolchain/src/cli.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-toolchain/src/cli.rs), [`crates/solix-toolchain/src/assets.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-toolchain/src/assets.rs), [`crates/solix-toolchain/src/process.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-toolchain/src/process.rs), [`crates/solix-toolchain/src/telemetry.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-toolchain/src/telemetry.rs), [`crates/solix-toolchain/src/diagnostics.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/crates/solix-toolchain/src/diagnostics.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The CLI Core subsystem forms the foundational runtime harness of the `solix` binary in `crates/solix-toolchain`. Every command invocation enters through this layer, which parses arguments, renders compiler diagnostics via `miette`, resolves and materializes self-contained toolchain assets, locates external host executables safely across operating systems, and collects execution and compilation telemetry. Isolating these cross-cutting concerns from individual subcommand implementations ensures consistent exit-code handling, deterministic error formatting, and uniform platform behavior across Linux, macOS, and Windows.

When `solix` starts, the [CLI Argument Dispatcher](spec--toolchain--cli--dispatcher) first attempts a zero-allocation-overhead fast path (`try_parse_fast_run_args`) for direct `solix run` invocations before falling back to full `clap` parsing and subcommand routing in `lib.rs::run`. Commands that compile or execute programs rely on [Compile & Run Telemetry](spec--toolchain--cli--telemetry) to sample OS resource usage and serialize `--metrics` reports, while commands that invoke external tools such as Cargo, CMake, Docker, or VS Code delegate binary discovery and command construction to the [Subprocess Execution Helper](spec--toolchain--cli--process_runner).

> [!NOTE]
> Self-contained distribution of the `solix` binary depends on [Compile-Time Embedded Assets](spec--toolchain--cli--embedded_assets), which packs the standard library (`solixlib`), Python scaffolding/build scripts, the VS Code `.vsix` extension, and the offline HTML wiki portal into the executable via `build.rs` and materializes them on demand into `$SOLIX_HOME/cache/`.

## CLI Core Modules

| Component | Focus |
| :--- | :--- |
| [Dispatcher](spec--toolchain--cli--dispatcher) | `try_parse_fast_run_args` fast path, `clap` routing for 19 subcommands, and `miette` diagnostics |
| [Process Runner](spec--toolchain--cli--process_runner) | Cross-platform `PATH` discovery (`PATHEXT` / Windows safety) and `Command` construction |
| [Telemetry](spec--toolchain--cli--telemetry) | Linux `/proc/self` resource sampling, `CompileMetricsReport`, and `RunMetricsReport` |
| [Embedded Assets](spec--toolchain--cli--embedded_assets) | Compile-time packed assets, `SOLIX_FORCE_EMBEDDED_ASSETS`, and `$SOLIX_HOME/cache/` materialization |

---

## References

### Uses / Redirects To
- [CLI Argument Dispatcher](spec--toolchain--cli--dispatcher) — Specifies `try_parse_fast_run_args`, `Cli` / `Commands` `clap` parsing, `lib.rs::run` routing, and `render_diagnostics`.
- [Subprocess Execution Helper](spec--toolchain--cli--process_runner) — Specifies `find_executable_in_search_paths`, `find_executable_in_path`, and `create_process_command` cross-platform wrapping.
- [Compile & Run Telemetry Reporter](spec--toolchain--cli--telemetry) — Specifies `ProcessTelemetry`, `capture_process_telemetry`, `CompileMetricsReport`, and `RunMetricsReport`.
- [Compile-Time Embedded Assets](spec--toolchain--cli--embedded_assets) — Specifies `build.rs` asset packing, `SOLIX_FORCE_EMBEDDED_ASSETS`, cache materialization, and first-run bootstrap triggers.
- [Commands Index](spec--toolchain--commands--README) — Documents the 19 subcommands routed by the dispatcher.
- [Bundled Bootstrap](spec--toolchain--store--bundled_bootstrap) — Details how embedded standard library packages are installed into `~/.solix/packages/`.
- [Wiki Generator](spec--toolchain--tools--wiki_generator) — Explains how static HTML documentation is staged for embedding and served by `solix wiki`.

### Used By / Referenced From
- [Toolchain Index](spec--toolchain--README) — Parent toolchain specification index categorizing CLI Core alongside store, commands, tools, and services.
- [Commands Index](spec--toolchain--commands--README) — References CLI Core helpers used across all 19 subcommand executors.
- [Installation Guide](guide--01_installation) — Uses `solix --version` and bundled asset verification handled by the CLI entrypoint.
