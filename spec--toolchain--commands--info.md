> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/commands/info.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix info` — Container, Disassembly & API Inspection

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | `crates/solix-toolchain/src/commands/info.rs`, [`crates/solix-toolchain/src/cli.rs`](../../../../../crates/solix-toolchain/src/cli.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Inspects `.slxb` binary containers or `.slxp` package archives, displaying headers, Symbol Identity digests, dependencies, API metadata (`--api`), or `.slxasm` bytecode disassembly (`--disasm`).

### Synopsis
```bash
solix info <TARGET> [-o, --output <PATH>] [--json] [--api] [--disasm] [--pkg-dir <DIR>]
```

---

## References

### Uses / Redirects To
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Dispatcher](spec--toolchain--cli--dispatcher) — Global routing & `--version`.
- [SLXB Format](spec--compilation--outputs--slxb_format) — Decoded binary header & sections.
- [SLXASM Disassembly](spec--compilation--outputs--slxasm_disassembly) — Rendered `--disasm` output.
- [SLXAST Metadata](spec--compilation--outputs--slxast_metadata) — Rendered `--api` export declarations.

### Used By / Referenced From
- [Commands Index](spec--toolchain--commands--README) — Parent CLI commands list.
- [CLI Overview Guide](guide--02_cli_overview) — Introductory showcase.
