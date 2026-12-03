> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/add.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix add` — Dependency Manifest Registration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/pkg.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Resolves a package requirement in the local store and adds/updates its typed `DependencySpec` entry in `manifest.yaml`.

### Synopsis
```bash
solix add <SPEC> [--path <DIR>] [--dep-profile <PROFILE>] [--visibility <private|public>] [--pkg-dir <DIR>]
```
* **Defaults:** `--path .`, `--dep-profile release`, `--visibility private`.

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [Requirement Syntax](spec--compilation--dependency_system--requirement_syntax) — Dependency specifier syntax.
- [Visibility Rules](spec--compilation--project_config--visibility_rules) — `private` vs `public` export rules.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
