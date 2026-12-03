> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/wiki.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix wiki` — Bundled Offline Documentation & Search Portal

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/wiki.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Extracts and launches the compile-time bundled HTML documentation portal (`guide/`, `architecture/`, `spec/`) with instant client-side search (`search_index.js`).

### Synopsis
```bash
solix wiki [TOPIC] [--search <QUERY>] [--no-open] [-o, --output <DIR>] [--path]
```
* **Options:** `TOPIC` / `--search` opens matching documentation directly; `--no-open` skips browser launch; `--output` writes an exported site copy; `--path` prints the materialized portal directory path.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Wiki Generator Tool](spec--toolchain--tools--wiki_generator) — Generates offline HTML portal.
- [Embedded Assets](spec--toolchain--cli--embedded_assets) — Compile-time embedded portal materialization.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
