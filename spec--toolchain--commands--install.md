> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/install.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix install` — Local Store, Bundled Stdlib & VS Code Installation

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/pkg.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Installs `.slxp` packages (`install package`), standalone `.slxb` binaries (`install binaries`), embedded stdlib bundles (`--bundled`), or the official VS Code extension (`--vscode`).

### Synopsis
```bash
solix install [package|binaries] [PATH] [--bundled] [--vscode] [-f, --force] [--profile <PROFILE>] [--pkg-dir <DIR>]
```

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Package Store](spec--toolchain--store--package_store) — Target local store paths.
- [Bundled Bootstrap](spec--toolchain--store--bundled_bootstrap) — `--bundled` extraction mechanics.
- [VS Code Extension](spec--toolchain--services--vscode--extension) — `--vscode` VSIX installation.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
