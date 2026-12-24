> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/compilation/inputs/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compiler Inputs Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/CompilationContext.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/CompilationContext.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The compiler inputs subsystem defines every configuration struct, source-tracking table, lexical coordinate primitive, plugin hook, and telemetry record consumed or populated by `CompilationPipeline`. Rather than passing ad-hoc global state between compiler stages, `solix-compilation` centralizes all inputs and intermediate artifacts inside `CompilationContext`, which is compiled under `#![forbid(unsafe_code)]` with deterministic value semantics so repeated builds produce identical results across host operating systems.

Before any compilation phase executes, user-supplied settings in [Compilation Options](spec--compilation--inputs--compilation_options) establish the build profile, target kind, linking mode, JIT policy, and initial source map. During context initialization, [Source File Mapping & Diagnostics Origin](spec--compilation--inputs--source_mapping) sorts source keys lexicographically to assign deterministic `u16` `source_id` indices, ensuring that [Source Spans & Lexical Token Streams](spec--compilation--inputs--spans_and_tokens) anchor every token, AST node, and diagnostic to an unambiguous file and byte range.

> [!NOTE]
> Downstream pipeline stages consume `CompilationContext` sequentially under the control flow rules documented in [Pipeline Index](spec--compilation--pipeline--README). Custom tooling and lints can also attach typed state to the `extensions` blackboard and emit `E9001` diagnostics through [Pluggable Compilation Phases](spec--compilation--inputs--phase_plugins), while [Compiler Phase Telemetry](spec--compilation--inputs--telemetry) captures per-phase wall-clock durations and throughput metrics automatically.

## Input Specifications

| Spec | Scope |
| :--- | :--- |
| [Compilation Options](spec--compilation--inputs--compilation_options) | `CompilationOptions` fields, `BuildProfile`, `LinkMode`, and builder defaults |
| [Source Mapping](spec--compilation--inputs--source_mapping) | Deterministic `u16` `source_id` ordering, `E0018` limit, and AST span remapping |
| [Spans & Tokens](spec--compilation--inputs--spans_and_tokens) | Byte-offset `Span { id, start, end }`, `Token`, and `TokenKind` keyword table |
| [Phase Plugins](spec--compilation--inputs--phase_plugins) | `CompilationPhase` trait, `PhaseDecision`, `extensions` blackboard, and `E9001` |
| [Compiler Telemetry](spec--compilation--inputs--telemetry) | `CompilerTelemetry` and `PhaseMetric` timing and size instrumentation |

---

## References

### Uses / Redirects To
- [Compilation Options (`CompilationOptions`)](spec--compilation--inputs--compilation_options) — Defines `CompilationOptions`, `BuildProfile`, `LinkMode`, and profile-driven optimization defaults consumed by `CompilationContext::new`.
- [Source File Mapping & Diagnostics Origin](spec--compilation--inputs--source_mapping) — Specifies deterministic `u16` `source_id` allocation, incremental invalidation, dependency graphs, and external `ProgramAst` span remapping.
- [Source Spans & Lexical Token Streams](spec--compilation--inputs--spans_and_tokens) — Defines `Span { id, start, end }`, `Token { kind, span }`, and the `TokenKind` terminal taxonomy shared across lexing, parsing, binding, and diagnostics.
- [Pluggable Compilation Phases (`CompilationPhase`)](spec--compilation--inputs--phase_plugins) — Documents the `CompilationPhase` trait, `PhaseDecision` flow control, the `extensions` `TypeId` blackboard, and `E9001` custom diagnostics.
- [Compiler Phase Telemetry (`CompilerTelemetry`)](spec--compilation--inputs--telemetry) — Details `PhaseMetric` and `CompilerTelemetry` instrumentation recorded by `CompilationPipeline::execute`.

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation architecture index routing to inputs, pipeline stages, bundling, outputs, and diagnostics.
- [Pipeline Index](spec--compilation--pipeline--README) — Sequential compilation phases that read `CompilationOptions` and mutate `CompilationContext` state.
