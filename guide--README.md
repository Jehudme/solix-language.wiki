> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/guide/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix User Guides Index

> [!TIP]
> These guides are hands-on tutorials designed to get you productive quickly. For full grammars, flags, internal algorithms, or API contracts, follow the links into [Architectures](architecture--README) and [Specifications](spec--README).

The `docs/guide/` track provides a progressive, task-oriented onboarding path for new Solix developers. Each tutorial focuses on practical workflows and minimal, runnable examples—starting with toolchain installation and everyday CLI commands, moving through core language syntax and object-oriented patterns, and finishing with native FFI extensions in Rust and C.

To keep each lesson concise and approachable, these guides intentionally avoid duplicating formal EBNF grammars, exhaustive CLI flag matrices, bytecode layouts, or ABI internals. Whenever you are ready to inspect the exact rules behind a feature, follow the contextual links inside each guide into the [Architecture Monographs](architecture--README) for system-wide explanations or the [Specifications Index](spec--README) for normative contracts.

## Learning Path

| # | Guide | Focus | Deep Reference |
| :--- | :--- | :--- | :--- |
| 01 | [Installation](guide--01_installation) | Install via installers or Cargo & verify with `solix --version` | [CLI Dispatcher](spec--toolchain--cli--dispatcher) |
| 02 | [CLI Overview](guide--02_cli_overview) | Everyday `solix` commands & starter flags | [Toolchain Architecture](architecture--toolchain) |
| 03 | [Hello World Project](guide--03_hello_world) | Step-by-step first Solix app | [New Command](spec--toolchain--commands--new) |
| 04 | [Variables & Types](guide--04_variables_and_types) | `const`, primitives, strings, tuples & arrays | [Language Types](spec--language--types) |
| 05 | [Control Flow](guide--05_control_flow) | `if`/`else`, `switch`, `for`, `while`, `do..while` | [Control Flow Spec](spec--language--statements--control_flow--README) |
| 06 | [Classes & OOP](guide--06_classes_and_oop) | Classes, inheritance, interfaces, enums & `::` vs `.` | [Declarations Spec](spec--language--statements--declarations--README) |
| 07 | [Memory & ARC](guide--07_memory_and_arc) | Deterministic RAII destructors & `weak` references | [Runtime Architecture](architecture--runtime) |
| 08 | [Error Handling](guide--08_error_handling) | `try`/`catch`/`finally`, `throw` & `assert` | [Runtime Unwinding](spec--runtime--memory--unwinding) |
| 09 | [Functions & Lambdas](guide--09_functions_and_lambdas) | Methods, function pointers & capture closures | [Lambdas Spec](spec--language--expressions--lambda) |
| 10 | [Generics](guide--10_generics) | Generic classes, methods & collections | [Generic Spec](spec--language--statements--declarations--generic) |
| 11 | [Native Extensions in Rust](guide--11_native_rust) | Authoring a native library with `solix-ffi` | [Rust FFI SDK](spec--runtime--ffi--rust_sdk) |
| 12 | [Native Extensions in C](guide--12_native_c) | Authoring a native library with `solix_ffi.h` | [C FFI SDK](spec--runtime--ffi--c_sdk) |
| 13 | [Multithreading & Cancellation](guide--13_multithreading) | `solix.core.Thread`, `start()` vs `run()`, RAII cleanup, and two-stage cancellation | [Runtime Traps](spec--runtime--errors--runtime_traps) |
| 14 | [Attributes](guide--attributes) | Built-in annotations, custom & generic attributes, `@Conditional`, and `@EntryPoint` reflection | [Attributes Spec](spec--language--attributes--README) |

## Next & Further Reading
- [Master Documentation Hub](Home)
- [Architectures Index](architecture--README)
- [Specifications Index](spec--README)
