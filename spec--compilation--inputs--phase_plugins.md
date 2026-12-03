> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/inputs/phase_plugins.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Pluggable Compilation Phases (`CompilationPhase`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | ``crates/solix-compilation/src/phases/phase.rs`, `crates/solix-compilation/src/pipeline.rs`` |
| **Last Verified** | `2026-12-03` |

## Summary
Defines the `CompilationPhase` trait and `PhaseDecision` control flow (`Continue`, `Abort`) allowing custom pipelines (e.g. `E9001` custom diagnostics) to inspect or halt compilation cleanly.

> [!NOTE]
> Defined with `#![forbid(unsafe_code)]` and deterministic value semantics so repeated builds remain reproducible across host OSes.

## Contract Details
* Defines the `CompilationPhase` trait and `PhaseDecision` control flow (`Continue`, `Abort`) allowing custom pipelines (e.g. `E9001` custom diagnostics) to inspect or halt compilation cleanly.

---

## References

### Uses / Redirects To
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Pipeline Index](spec--compilation--pipeline--README) — Pipeline stages consuming inputs.
- [Emission Errors](spec--compilation--diagnostics--emission_errors) — `E9001` custom phase errors.

### Used By / Referenced From
- [Inputs Index](spec--compilation--inputs--README) — Parent inputs group.
- [Toolchain Check Command](spec--toolchain--commands--check) — Configures semantic-only inputs.
- [Toolchain Compile Command](spec--toolchain--commands--compile) — Configures bytecode emission inputs.
