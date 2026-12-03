> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/toolchain/services/dap/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Debug Adapter Protocol (`solix-dap`) Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-dap/src/`](../../../../../../crates/solix-dap/src/) |
| **Last Verified** | `2026-12-03` |

## Summary
Specifies interactive source-level debugging via `solix-dap` and VM debug hooks.

## DAP Components

- [DAP Server & Message Transport (`server.rs`)](spec--toolchain--services--dap--protocol) — Implements JSON Content-Length DAP message framing over `--stdio` or TCP `--port`, dispatching `initialize`, `launch`, `configurationDone`, `disconnect`, and `terminate`.
- [Debuggee Compilation & Launch Pipeline (`server.rs`)](spec--toolchain--services--dap--launch) — Compiles target `.slx` or `.slxp` with `debug_symbols = true`, `jit_mode = JitMode::Off`, inferred root package metadata (`infer_root_package_from_sources`), and attaches `VmDebugHook`.
- [Source Breakpoint Resolution (`state.rs`, `controller.rs`)](spec--toolchain--services--dap--breakpoints) — Maps source line/column breakpoints onto bytecode `SourceMapEntry` PC offsets, handling `continue`, `next` (stepOver), `stepIn`, `stepOut`, and `pause`.
- [Threads, Stack Frames, Scopes & Variables (`state.rs`)](spec--toolchain--services--dap--state) — Exposes VM call stacks via `inspect_frame_locals`, object fields via `inspect_object_fields`, and arrays via `inspect_array_elements` inside structured variable references.
- [Interactive Debug Expression Evaluator (`evaluator.rs`)](spec--toolchain--services--dap--evaluator) — Evaluates Watch / Debug Console expressions against paused frame locals, instance fields, and static globals cleanly.

---

## References

### Uses / Redirects To
- [DAP Server & Message Transport (`server.rs`)](spec--toolchain--services--dap--protocol) — Implements JSON Content-Length DAP message framing over `--stdio` or TCP `--port`, dispatc
- [Debuggee Compilation & Launch Pipeline (`server.rs`)](spec--toolchain--services--dap--launch) — Compiles target `.slx` or `.slxp` with `debug_symbols = true`, `jit_mode = JitMode::Off`, 
- [Source Breakpoint Resolution (`state.rs`, `controller.rs`)](spec--toolchain--services--dap--breakpoints) — Maps source line/column breakpoints onto bytecode `SourceMapEntry` PC offsets, handling `c
- [Threads, Stack Frames, Scopes & Variables (`state.rs`)](spec--toolchain--services--dap--state) — Exposes VM call stacks via `inspect_frame_locals`, object fields via `inspect_object_field
- [Interactive Debug Expression Evaluator (`evaluator.rs`)](spec--toolchain--services--dap--evaluator) — Evaluates Watch / Debug Console expressions against paused frame locals, instance fields, 
- [Runtime Loader](spec--runtime--loader--binary_loader) — Loads target binaries with debug maps.
- [JIT Eligibility](spec--runtime--execution--jit--eligibility) — Disables JIT during debug launches.
- [Virtual Machine](spec--runtime--embedding--virtual_machine) — Runtime `VmDebugHook` interface.

### Used By / Referenced From
- [Services Index](spec--toolchain--services--README) — Parent services group.
- [DAP Command](spec--toolchain--commands--dap) — Launches debug adapter.
- [VS Code Debug Client](spec--toolchain--services--vscode--debug_client) — Consuming IDE debugger client.
