> **Documentation Snapshot:** Published for **Solix v3.2.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.2.0/docs/guide/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Developer Guides — Index

Welcome to the Solix developer guides. These documents are written for developers building applications, libraries, and native extensions in Solix. They cover core language mechanics, type semantics, memory architecture, package distribution, tooling, and ecosystem integration.

---

## Guides Directory

| # | Guide | Primary Topics |
|---|---|---|
| 1 | [`01_getting_started.md`](guide--01_getting_started) | Installation, Cargo build, `solix new`, `solix new native`, `solix build`, `solix run`, `manifest.yaml` |
| 2 | [`02_variables_and_types.md`](guide--02_variables_and_types) | All 13 primitive types, declarations, `const` immutability, arrays, `String`, `null` semantics |
| 3 | [`03_control_flow.md`](guide--03_control_flow) | `if/else`, `while`, `do-while`, `for`, `switch`, `break`, `continue`, `return` |
| 4 | [`04_classes_and_oop.md`](guide--04_classes_and_oop) | Classes, constructors, destructors (`~ClassName()`), inheritance, interfaces, `virtual`/`override`, operators |
| 5 | [`05_memory_management_and_arc.md`](guide--05_memory_management_and_arc) | ARC, 8-byte headers, strong/weak references, cycle breaking, deterministic LIFO destruction |
| 6 | [`06_error_handling.md`](guide--06_error_handling) | Exception hierarchy, `try/catch/finally`, zero-cost table unwinding, custom exceptions |
| 7 | [`07_functions_and_lambdas.md`](guide--07_functions_and_lambdas) | Static methods, function pointers `ret(*)(params)`, lambdas `=>`, closures, ARC captures |
| 8 | [`08_generics_and_templates.md`](guide--08_generics_and_templates) | Generic classes, multiple type parameters, deduction, monomorphization pipeline |
| 9 | [`09_native_plugins.md`](guide--09_native_plugins) | Dual-mode C, C++ (`solix::ffi`), and Rust (`solix-ffi`) extensions, ABI conventions, dynamic loader (`.so`/`.dll`/`.dylib`) |
| 10 | [`packaging_and_resources.md`](guide--packaging_and_resources) | Single-file `.slxp` package containers, manifest specification, native discovery, `Resource` API |
| 11 | [`editors_vscode.md`](guide--editors_vscode) | Visual Studio Code syntax highlighting, Language Server Protocol (`solix-lsp`), configuration |
| 12 | [`release.md`](guide--release) | Automated build pipelines, cross-compilation, packaging, and release automation |
| 13 | [`build_system.md`](guide--build_system) | Pure-Rust `solix build` architecture, `manifest.yaml` profiles/hooks/natives, and cross-compilation |
| 14 | [`embedding_rust_api.md`](guide--embedding_rust_api) | In-memory compilation and VM embedding guide using `solix-compilation` and `solix-runtime` Rust APIs |

---

## Technical Specifications & Architecture

- [Architecture Deep Dives](architecture--README) — Compiler pipeline, 64-bit Register VM, byte-addressed heap, and binder passes
- [Language Specifications](spec--README) — Comprehensive grammar, statement, expression, and standard library specifications
- [Solix Wiki](wiki--README) — Keyword reference, diagnostics catalog, and primitive guides
