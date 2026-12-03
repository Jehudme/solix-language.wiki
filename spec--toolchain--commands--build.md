> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/build.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix build` — Declarative Project & Native Packaging (`.slxp`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/build.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Executes Phases 0–6 of `manifest.yaml` building: environment checks, pre/post hooks, Docker-containerized Cargo/CMake native libraries, Solix bytecode compilation, checksums, and `.slxp` packaging.

### Synopsis
```bash
solix build [PATH] [OPTIONS]
```
### Flags
* `PATH` (default `.`), `--platform <TARGET>`, `--profile <PROFILE>`, `-i, --install` (`--sync`), `-f, --force`, `--check-env` (`--verify-only`), `--target <TRIPLE>`, `--jit <off|tiered|eager>`, `--kind <executable|library>`, `--embed-ast` / `--no-embed-ast`, `--strip-dead-code` / `--no-strip-dead-code`, `--disasm`.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Project Builder](spec--compilation--bundling--project_builder) — Full Phase 0–6 build orchestration.
- [SLXP Container](spec--compilation--bundling--slxp_container) — Packaged ZIP output format.
- [Cross Compilation](spec--compilation--bundling--cross_compilation) — `--platform` & Docker matrix.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
