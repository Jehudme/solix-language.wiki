> **Documentation Snapshot:** Published for **Solix v3.10.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.0/docs/spec/runtime/errors/toolchain_cli.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Toolchain CLI Diagnostics (`E0351`–`E0353`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `runtime` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-toolchain/src/commands/run.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/run.rs), [`crates/solix-toolchain/src/commands/doc.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-toolchain/src/commands/doc.rs) |
| **Last Verified** | `2026-12-06` |

## Summary

Diagnostics `E0351`–`E0353` are CLI-level toolchain error codes emitted by `solix run` and `solix doc`. They were assigned dedicated codes in the `E035x` range to avoid colliding with [`EmissionError`](spec--compilation--diagnostics--emission_errors) (`E0301`–`E0314`).

## Diagnostic Catalog

### `E0351` — Entrypoint Symbol Not Found

**Trigger Condition:** Emitted by `crates/solix-toolchain/src/commands/run.rs` when an explicit `--entry <SYMBOL>` override or manifest-configured entrypoint symbol does not exist in the loaded program or container.

```text
Runtime error: [E0351] Specified entrypoint symbol '<symbol>' was not found in the loaded program or container.
```

### `E0352` — Documentation Output Write Failure

**Trigger Condition:** Emitted by `crates/solix-toolchain/src/commands/doc.rs` when `solix doc` fails to create the `--output` directory or fails to write generated HTML or Markdown documentation files (`README.md`, `style.css`, `index.html`, or per-type pages).

```text
[E0352] Failed to create documentation output directory '<dir>'
```

### `E0353` — Documentation Source Discovery Failure

**Trigger Condition:** Emitted by `crates/solix-toolchain/src/commands/doc.rs` when `solix doc` fails to parse a project manifest, fails to read a source directory or `.slx` file, or discovers zero `.slx` source files in the target workspace.

```text
[E0353] No Solix source files (*.slx) found for documentation in '<path>'
```

---

## References

### Uses / Redirects To
- [Runtime Errors Index](spec--runtime--errors--README) — Parent runtime errors group.
- [Toolchain Run Command](spec--toolchain--commands--run) — Documents `--entry` and `[E0351]`.
- [Toolchain Doc Command](spec--toolchain--commands--doc) — Documents `[E0352]` and `[E0353]`.
- [Documentation Generator](spec--toolchain--tools--doc_generator) — Documents source discovery (`[E0353]`) and output rendering (`[E0352]`).

### Used By / Referenced From
- [Runtime Errors Index](spec--runtime--errors--README) — Parent runtime errors group.
