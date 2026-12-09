> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/toolchain/services/dap/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Debug Adapter Protocol (`solix-dap`) Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `toolchain` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-dap/src/`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix-dap` crate implements a Debug Adapter Protocol (DAP) server that provides interactive, source-level debugging for Solix programs. Built with `#![forbid(unsafe_code)]`, it acts as the protocol bridge between IDE debug clients—such as the [VS Code Debug Client](spec--toolchain--services--vscode--debug_client)—and the Solix virtual machine's [`VmDebugHook`](spec--runtime--embedding--virtual_machine) execution-interception interface. Rather than embedding debugger-specific logic inside the runtime interpreter, `solix-dap` attaches an external controller to a paused or stepping `VirtualMachine` instance, keeping release execution free of debugger overhead.

A debugging session begins when the [DAP Command](spec--toolchain--commands--dap) invokes `run_dap_server_blocking`, which establishes a JSON-RPC `Content-Length`-framed transport over `--stdio` or a local TCP `--port` as specified in [DAP Server & Message Transport](spec--toolchain--services--dap--protocol). Upon receiving a `launch` request, the adapter prepares the debuggee from a `.slx` source file, a `.slxb` compiled bytecode binary, or a `.slxp`/`.slxarc` package archive as detailed in [Debuggee Compilation & Launch Pipeline](spec--toolchain--services--dap--launch), enforcing `JitMode::Off` and `BuildProfile::Debug` so that `SourceMapEntry` tables and local variable metadata remain intact.

Once execution is underway, `DapController` intercepts instruction dispatch and exception events to enforce line breakpoints, function breakpoints, conditional guards, logpoints, and source-level stepping modes as documented in [Source Breakpoint Resolution & Execution Control](spec--toolchain--services--dap--breakpoints). Whenever execution pauses, the adapter exposes call stacks, scopes, registers, heap objects, and arrays through transient variable handles ([Threads, Stack Frames, Scopes & Variables](spec--toolchain--services--dap--state)), while Watch, Hover, and conditional breakpoint expressions are resolved side-effect-free against the active frame ([Interactive Debug Expression Evaluator](spec--toolchain--services--dap--evaluator)).

> [!NOTE]
> Because `solix-dap` disables JIT compilation via `JitMode::Off` during debug launches, every instruction executes through the VM interpreter loop where `VmDebugHook::before_instruction` is guaranteed to fire. See [JIT Eligibility](spec--runtime--execution--jit--eligibility) for how JIT mode selection interacts with debug hooks.

## DAP Components

| Specification | Source File(s) | Responsibility |
| :--- | :--- | :--- |
| [DAP Server & Message Transport](spec--toolchain--services--dap--protocol) | [`server.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src/server.rs) | Manages `--stdio` and TCP `--port` DAP transport, capability negotiation, `Modules`/`Disassemble` queries, and session lifecycle. |
| [Debuggee Compilation & Launch Pipeline](spec--toolchain--services--dap--launch) | [`server.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src/server.rs) | Compiles `.slx` projects or loads `.slxb`/`.slxp`/`.slxarc` targets with debug symbols, configures `RuntimeOptions`, and initializes the entry frame. |
| [Source Breakpoint Resolution & Execution Control](spec--toolchain--services--dap--breakpoints) | [`controller.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src/controller.rs), [`state.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src/state.rs) | Resolves source lines to `SourceMapEntry` PCs and drives `DapController` for breakpoints, exceptions, logpoints, pause, and stepping. |
| [Threads, Stack Frames, Scopes & Variables](spec--toolchain--services--dap--state) | [`state.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src/state.rs), [`server.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src/server.rs) | Exposes threads, `StackFrame` unwinding, `VariableReferenceManager` scopes, register/heap inspection, and `SetVariable` mutation. |
| [Interactive Debug Expression Evaluator](spec--toolchain--services--dap--evaluator) | [`evaluator.rs`](https://github.com/Jehudme/solix-language/blob/v3.8.0/crates/solix-dap/src/evaluator.rs) | Evaluates Watch, Hover, and breakpoint condition expressions, hit-count predicates, and `{expr}` logpoint templates. |

---

## References

### Uses / Redirects To
- [DAP Server & Message Transport](spec--toolchain--services--dap--protocol) — Specifies the `--stdio` and TCP `--port` JSON Content-Length transport loop, capability negotiation, and session teardown.
- [Debuggee Compilation & Launch Pipeline](spec--toolchain--services--dap--launch) — Specifies how `.slx`, `.slxb`, and `.slxp`/`.slxarc` targets are compiled or loaded with debug symbols and `JitMode::Off`.
- [Source Breakpoint Resolution & Execution Control](spec--toolchain--services--dap--breakpoints) — Specifies `SourceMapEntry` breakpoint snapping, `DapController` hook dispatch, and `SteppingState` transitions.
- [Threads, Stack Frames, Scopes & Variables](spec--toolchain--services--dap--state) — Specifies stack frame unwinding, `VariableReferenceManager` handle allocation, and register/object/array inspection.
- [Interactive Debug Expression Evaluator](spec--toolchain--services--dap--evaluator) — Specifies expression parsing, operator precedence, hit-count checks, and logpoint template interpolation.
- [Binary Loader](spec--runtime--loader--binary_loader) — Loads `.slxb` and `.slxp` binaries along with their embedded source maps and symbol tables.
- [JIT Eligibility](spec--runtime--execution--jit--eligibility) — Governs `JitMode::Off` enforcement so the interpreter loop invokes `VmDebugHook` on every instruction.
- [Virtual Machine](spec--runtime--embedding--virtual_machine) — Defines the `VirtualMachine` runtime, `VmDebugHook` callbacks, and frame/heap inspection APIs consumed by `solix-dap`.

### Used By / Referenced From
- [Services Index](spec--toolchain--services--README) — Parent toolchain services category indexing `lsp`, `dap`, and `vscode`.
- [DAP Command](spec--toolchain--commands--dap) — CLI entrypoint (`solix dap`) that parses `--stdio` and `--port` flags and launches `run_dap_server_blocking`.
- [VS Code Debug Client](spec--toolchain--services--vscode--debug_client) — IDE client that spawns `solix dap` and consumes its DAP protocol responses and events.
