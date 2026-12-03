> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/cli/dispatcher.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# CLI Argument Dispatcher (`cli.rs`, `main.rs`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/cli.rs, crates/solix-toolchain/src/main.rs` |
| **Last Verified** | `2026-12-03` |

## Summary
Parses `solix` CLI invocations via `clap`, prints `--version` cleanly, runs first-use bundled package bootstrap, and routes each of the 19 `Commands` variants to its command executor.

## CLI Component Contract
* Parses `solix` CLI invocations via `clap`, prints `--version` cleanly, runs first-use bundled package bootstrap, and routes each of the 19 `Commands` variants to its command executor.

---

## References

### Uses / Redirects To
- [CLI Core Index](spec--toolchain--cli--README) — Parent CLI core group.

### Used By / Referenced From
- [CLI Core Index](spec--toolchain--cli--README) — Parent CLI core group.
