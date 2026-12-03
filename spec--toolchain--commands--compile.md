> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/compile.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix compile` — Bytecode Container Compilation (`.slxb`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/compile.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Compiles raw `.slx` source files (`solix compile source`) or a manifest package (`solix compile package` / default) directly into a `.slxb` bytecode container.

### Synopsis
```bash
solix compile [source|package] <FILES_OR_PATH> [OPTIONS]
```
### Flags (`compile`, `compile source`, `compile package`)
* **Inputs & Dependencies:** `-o, --output <PATH>`, `--deps-source <FILE>` (`--deps-file`), `--deps-package <SLXP>`, `--deps-binaries <SLXB>`, `-d, --deps <SPEC>`, `-l, --lib`, `--name <NAME>`, `-V, --version <VER>` (`0.1.0`), `--description <TEXT>`, `--profile <PROFILE>` (`release`), `--pkg-dir <DIR>`.
* **Codegen & Output Controls:** `--emit-api <PATH>`, `--check`, `--time`, `--metrics [text|json]`, `--inline-threshold <N>` (`8`), `-e, --entry <SYMBOL>`, `--link <MODE>` (`dynamic` | `static`), `--static`, `--install` (`--sync`), `-f, --force-install`, `--no-verify`, `--jit <off|tiered|eager>`, `--kind <executable|library>`, `--embed-ast` / `--no-embed-ast`, `--strip-dead-code` / `--no-strip-dead-code`, `--disasm`.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Compilation Options](spec--compilation--inputs--compilation_options) — Maps CLI flags to compiler options.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Emitted `.slxb` binary artifact.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
