> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/inputs/source_mapping.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Source File Mapping & Diagnostics Origin

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | ``crates/solix-common/src/span.rs`, `crates/solix-compilation/src/phases/parser/statements/span_remap.rs`` |
| **Last Verified** | `2026-12-03` |

## Summary
Associates compiled AST spans and bytecode source maps with `SourceId` indices and file path tables for multi-file packages and manifest-synthesized entrypoints.

> [!NOTE]
> Defined with `#![forbid(unsafe_code)]` and deterministic value semantics so repeated builds remain reproducible across host OSes.

## Contract Details
* Associates compiled AST spans and bytecode source maps with `SourceId` indices and file path tables for multi-file packages and manifest-synthesized entrypoints.

---

## References

### Uses / Redirects To
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Pipeline Index](spec--compilation--pipeline--README) — Pipeline stages consuming inputs.
- [Language Architecture](architecture--language) — Surface language semantics.

### Used By / Referenced From
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Toolchain Check Command](spec--toolchain--commands--check) — Configures semantic-only inputs.
- [Toolchain Compile Command](spec--toolchain--commands--compile) — Configures bytecode emission inputs.
