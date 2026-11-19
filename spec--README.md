> **Documentation Snapshot:** Published for **Solix v1.6.3** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.6.3/docs/spec/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Formal Specifications Index

This directory contains the authoritative, normative technical specifications for the Solix language compiler, 64-bit register-based virtual machine, memory runtime, standard library, and package toolchain.

Per [`GL-0012`](https://github.com/Jehudme/solix-language/blob/v1.6.3/docs/guidelines/authoring-features-and-wiki.md), specifications serve as the normative source of truth for systems engineers and toolchain contributors.

---

## 1. Core Language & Architecture Specifications

* [**Lexical Grammar & Tokenization**](spec--lexical): UTF-8 encoding, comments, string escapes, number literals (hex, binary, underscore separators), and complete token dictionary.
* [**Type System, Hierarchy & Semantics**](spec--types): Primitive types, reference classes, structural tuples, function pointers, nominal subtyping, and operator overloading rules.
* [**Diagnostics & Error Reporting**](spec--diagnostics): Canonical error formatting, line and column spans, diagnostic severity levels, and category codes.
* [**64-Bit Register VM ISA & Opcode Matrix**](spec--vm_isa): Register execution model, Instruction Formats A/B/C/Call, sliding register window ABI, opcode taxonomy, and modular multi-entrypoint lifecycle.
* [**Disassembly Format (`.slxasm` / `.slxdasm`)**](spec--disassembly-format-slxasm): Constant pools, vtables, `.function` headers, operand syntax, instruction flags, and exception tables.
* [**Optimizer & AST Inliner**](spec--optimizer-and-inliner): Dead-code elimination, leaf function inlining, LICM constant hoisting, and peephole superinstruction fusion.
* [**Binary Formats (`.slxb` & `.slxarc`)**](spec--binary-formats-slxb-and-slxarc): On-disk bytecode binary containers and cross-platform archive packaging layouts.
* [**Package Solver & Dual-Mode Linking**](spec--package-solver-and-linking): SemVer dependency resolution, profile fallback, dynamic quickening, and static linking.
* [**Native Interoperability & C-FFI ABI**](spec--native_interop): C-ABI bridge, `solix-ffi` SDK, plugin loader, data layout conversions, and dynamic shared library integration.

---

## 2. Statement & Expression Compilation Specifications ([`statements/`](spec--statements--README))

Detailed specifications defining the AST representations, binder type rules, and 64-bit Register VM lowering for all 44 language constructs:

### 2.1. Compilation Units & Modules ([`statements/modules/`](spec--statements--modules--package_statement))
* [`package_statement.md`](spec--statements--modules--package_statement) — Namespace boundaries & compilation unit isolation
* [`import_statement.md`](spec--statements--modules--import_statement) — Selective & wildcard symbol imports
* [`alias_statement.md`](spec--statements--modules--alias_statement) — Type synonyms & generic alias substitutions

### 2.2. Declarations ([`statements/declarations/`](spec--statements--declarations--class_declaration))
* [`class_declaration.md`](spec--statements--declarations--class_declaration) — Reference types, single inheritance, and VTables
* [`interface_declaration.md`](spec--statements--declarations--interface_declaration) — Abstract contracts & multiple interface conformance
* [`enum_declaration.md`](spec--statements--declarations--enum_declaration) — Strongly typed discrete enumerations
* [`field_declaration.md`](spec--statements--declarations--field_declaration) — Static, instance, and `weak` cycle-breaking fields
* [`constructor_declaration.md`](spec--statements--declarations--constructor_declaration) — Initializer lists, `super()` chaining, and heap allocation
* [`destructors.md`](spec--statements--declarations--destructors) — Deterministic RAII cleanup, subclass-to-base inheritance chaining, and exception stack unwinding
* [`method_declaration.md`](spec--statements--declarations--method_declaration) — Static, virtual, and abstract member functions
* [`operator_declaration.md`](spec--statements--declarations--operator_declaration) — Operator overloading for `+`, `-`, `*`, `/`, `=`
* [`generic_declaration.md`](spec--statements--declarations--generic_declaration) — Template metaprogramming, classes, methods, and monomorphization
* [`tuple_primitive.md`](spec--statements--declarations--tuple_primitive) — First-class `tuple` primitive, variadic packs `<args...>`, and deterministic RAII cleanup

### 2.3. Control Flow ([`statements/control_flow/`](spec--statements--control_flow--while_statement))
* [`block_statement.md`](spec--statements--control_flow--block_statement) — Lexical scope boundaries & ARC scope-exit cleanup
* [`variable_declaration.md`](spec--statements--control_flow--variable_declaration) — Register allocation, primitives vs. reference types
* [`expression_statement.md`](spec--statements--control_flow--expression_statement) — Side-effect evaluation & temporary reference `DEC_REF`
* [`if_statement.md`](spec--statements--control_flow--if_statement) — Boolean predicate branching & short-circuit jumps
* [`while_statement.md`](spec--statements--control_flow--while_statement) — Pre-test loop iteration & loop context labels
* [`do_while_statement.md`](spec--statements--control_flow--do_while_statement) — Post-test single-pass guarantee
* [`for_statement.md`](spec--statements--control_flow--for_statement) — Induction variable scoping, step expressions, and iteration
* [`switch_statement.md`](spec--statements--control_flow--switch_statement) — Multi-way jump tables, case matching, and fall-through
* [`break_statement.md`](spec--statements--control_flow--break_statement) — Non-local escape & intermediate block ARC unwinding
* [`continue_statement.md`](spec--statements--control_flow--continue_statement) — Iteration advancement & intermediate block cleanup
* [`return_statement.md`](spec--statements--control_flow--return_statement) — Frame termination, return values, receiver/parameter cleanup
* [`throw_statement.md`](spec--statements--control_flow--throw_statement) — Exception hierarchy enforcement & zero-cost unwinding
* [`try_catch_finally_statement.md`](spec--statements--control_flow--try_catch_finally_statement) — Exception matching tables, parameter binding, `finally` guarantees
* [`intrinsics.md`](spec--statements--control_flow--intrinsics) — Language intrinsics `assert` invariant validation and `exit` process termination

### 2.4. Expressions ([`statements/expressions/`](spec--statements--expressions--assignment_expression))
* 16 granular expression specifications including [`assignment_expression.md`](spec--statements--expressions--assignment_expression), [`binary_expression.md`](spec--statements--expressions--binary_expression), [`cast_expression.md`](spec--statements--expressions--cast_expression), [`instanceof_expression.md`](spec--statements--expressions--instanceof_expression), [`lambda_expression.md`](spec--statements--expressions--lambda_expression), and [`new_instance_expression.md`](spec--statements--expressions--new_instance_expression).

---

## 3. Standard Library Component Specifications ([`libraries/`](spec--libraries--README))

Normative contracts for the standard library modules live under [`libraries/solixlib/`](spec--libraries--solixlib--README).

---

## 4. CLI Toolchain & Language Server Specifications ([`tools/`](spec--tools--README))

* [**CLI Specifications (`tools/cli/`)**](spec--tools--cli--README): Subcommand specifications and [`manifest.toml`](spec--tools--cli--manifest) contract.
* [**Language Server Specifications (`tools/lsp/`)**](spec--tools--lsp--README): [`protocol.md`](spec--tools--lsp--protocol), [`navigation.md`](spec--tools--lsp--navigation), [`intelligence.md`](spec--tools--lsp--intelligence).
