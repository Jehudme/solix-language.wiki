> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/inputs/telemetry.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compiler Phase Telemetry (`CompilerTelemetry`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | ``crates/solix-compilation/src/telemetry.rs`` |
| **Last Verified** | `2026-12-03` |

## Summary
Captures per-phase wall-clock timing (`PhaseMetric`), AST/symbol counts, and bytecode sizes surfaced through `--time` and benchmark harnesses.

> [!NOTE]
> Defined with `#![forbid(unsafe_code)]` and deterministic value semantics so repeated builds remain reproducible across host OSes.

## Contract Details
* Captures per-phase wall-clock timing (`PhaseMetric`), AST/symbol counts, and bytecode sizes surfaced through `--time` and benchmark harnesses.

---

## References

### Uses / Redirects To
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Pipeline Index](spec--compilation--pipeline--README) — Pipeline stages consuming inputs.

### Used By / Referenced From
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Toolchain Check Command](spec--toolchain--commands--check) — Configures semantic-only inputs.
- [Toolchain Compile Command](spec--toolchain--commands--compile) — Configures bytecode emission inputs.
