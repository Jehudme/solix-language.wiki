> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/clean.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix clean` — Build Artifact & Cache Cleanup

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/clean.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Removes generated `build/` artifacts and `build/.cache/` native/package caches with preview support.

### Synopsis
```bash
solix clean [PATH] [--cache-only] [--dry-run]
```
* **Defaults:** `PATH = .`. Use `--cache-only` to retain `.slxp`/`.slxb` build outputs while purging `.cache/`, or `--dry-run` to inspect removals safely.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Package Cache](spec--toolchain--store--package_cache) — Cleaned local & project caches.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
