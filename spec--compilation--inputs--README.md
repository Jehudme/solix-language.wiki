> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/compilation/inputs/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Compiler Inputs Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `compilation` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/CompilationContext.rs`](../../../../../crates/solix-compilation/src/CompilationContext.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Indexes the data structures and customization hooks passed into `CompilationPipeline`.

## Input Specifications

| Spec | Scope |
| :--- | :--- |
| [Compilation Options](spec--compilation--inputs--compilation_options) | Configuration flags & solver inputs |
| [Source Mapping](spec--compilation--inputs--source_mapping) | File ID mapping & span remapping |
| [Spans & Tokens](spec--compilation--inputs--spans_and_tokens) | Immutable byte spans and `Token` streams |
| [Phase Plugins](spec--compilation--inputs--phase_plugins) | Custom `CompilationPhase` trait & abort rules (`E9001`) |
| [Compiler Telemetry](spec--compilation--inputs--telemetry) | Per-phase timing & size metrics |

---

## References

### Uses / Redirects To
- [Compilation Options (`CompilationOptions`)](spec--compilation--inputs--compilation_options) — Defines compiler input configuration (`profile`, `codes`, `package_name`, `entry_point`, `
- [Source File Mapping & Diagnostics Origin](spec--compilation--inputs--source_mapping) — Associates compiled AST spans and bytecode source maps with `SourceId` indices and file pa
- [Source Spans & Lexical Token Streams](spec--compilation--inputs--spans_and_tokens) — Defines byte-offset `Span { start, end, source_id }` coordinates and `Token { kind, span }
- [Pluggable Compilation Phases (`CompilationPhase`)](spec--compilation--inputs--phase_plugins) — Defines the `CompilationPhase` trait and `PhaseDecision` control flow (`Continue`, `Abort`
- [Compiler Phase Telemetry (`CompilerTelemetry`)](spec--compilation--inputs--telemetry) — Captures per-phase wall-clock timing (`PhaseMetric`), AST/symbol counts, and bytecode size

### Used By / Referenced From
- [Compilation Index](spec--compilation--README) — Parent compilation domain.
- [Pipeline Index](spec--compilation--pipeline--README) — Consumes these inputs.
