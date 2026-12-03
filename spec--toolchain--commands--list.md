> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/list.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix list` — Local Store Inventory & Inspection

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/pkg.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Enumerates installed packages (`package`) and standalone binaries (`binaries`) in `~/.solix/` with target kinds, versions, sizes, and digests.

### Synopsis
```bash
solix list [-f, --filter <TEXT>] [--profile <PROFILE>] [-k, --kind <package|binaries>] [--sort <name|version|size>] [-r, --reverse] [--json] [-o, --output <PATH>] [--pkg-dir <DIR>]
```

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Package Store](spec--toolchain--store--package_store) — Scanned local store.
- [Local Registry](spec--toolchain--store--registry) — Metadata source.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
