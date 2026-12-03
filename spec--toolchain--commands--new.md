> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/new.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix new` — Project & Native Subproject Scaffolding

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/new.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Scaffolds a new declarative Solix package project (`solix new package <PATH>`) or dual-mode Cargo/CMake native plugin (`solix new native`), generating `manifest.yaml` and starter sources.

### Synopsis
```bash
solix new [package|native] <PATH> [OPTIONS]
```
### Subcommands & Flags
* **`solix new [package] <PATH>`:** `--name <NAME>`, `--version <VER>` (`0.1.0`), `--description <TEXT>`, `--license <SPDX>` (`Apache-2.0`), `--author <AUTHOR>`, `--main <ENTRY>` (`Main::main`), `--test <ENTRY>` (`TestRunner::test`), `--lib`, `--native [LANG]` (`rust`), `--no-native`, `--no-std`, `-d, --deps <SPEC>`, `--force`.
* **`solix new native`:** `-p, --project <DIR>`, `--name <NAME>`, `--version <VER>` (`0.1.0`), `--lang <LANG>` (`rust` | `c` | `cpp`), `-o, --output <DIR>`, `--platforms <LIST>`, `--profile <LIST>`, `--description <TEXT>`, `--license <SPDX>`, `--author <AUTHOR>`, `--no-register`, `--force`.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Manifest Schema](spec--compilation--project_config--manifest_schema) — Generated `manifest.yaml` structure.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
