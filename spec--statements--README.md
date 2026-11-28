> **Documentation Snapshot:** Published for **Solix v3.2.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.2.0/docs/spec/statements/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Language Reference: Statements & Constructs

This directory contains the practical, code-first language reference for all 43 specification documents (representing 44 language constructs, including `assert` and `exit` intrinsics) in Solix.

Each document focuses strictly on the architecture and mechanics of the construct:
1. **Overview & Purpose**: Direct, plain-English explanation of what the construct does, why it exists, and its core language rules.
2. **Compilation & Runtime Mechanics (With Real Bytecode)**: How the Solix compiler lowers the code, showing side-by-side Solix source code and compiled VM bytecode, along with stack and ARC refcount operations.
---

## Directory Index

### Part I: Compilation Unit & Modules (`modules/`)
- [`package_statement.md`](spec--statements--modules--package_statement) — Namespace boundaries & compilation unit isolation
- [`import_statement.md`](spec--statements--modules--import_statement) — Selective & wildcard symbol imports
- [`alias_statement.md`](spec--statements--modules--alias_statement) — Type synonyms & generic alias substitutions

### Part II: Declarations (`declarations/`)
- [`class_declaration.md`](spec--statements--declarations--class_declaration) — Reference types, single inheritance, and VTables
- [`interface_declaration.md`](spec--statements--declarations--interface_declaration) — Abstract contracts & multiple interface conformance
- [`enum_declaration.md`](spec--statements--declarations--enum_declaration) — Strongly typed discrete enumerations
- [`field_declaration.md`](spec--statements--declarations--field_declaration) — Static, instance, and `weak` cycle-breaking fields
- [`constructor_declaration.md`](spec--statements--declarations--constructor_declaration) — Initializer lists, `super()` chaining, and heap allocation
- [`destructors.md`](spec--statements--declarations--destructors) — Deterministic RAII cleanup, subclass-to-base inheritance chaining, and exception stack unwinding
- [`method_declaration.md`](spec--statements--declarations--method_declaration) — Static, virtual, and abstract member functions
- [`operator_declaration.md`](spec--statements--declarations--operator_declaration) — Operator overloading for `+`, `-`, `*`, `/`, `=`
- [`generic_declaration.md`](spec--statements--declarations--generic_declaration) — Template metaprogramming, classes, methods, and monomorphization
- [`tuple_primitive.md`](spec--statements--declarations--tuple_primitive) — First-class `tuple` primitive, variadic packs `<args...>`, and deterministic RAII cleanup

### Part III: Control Flow & Execution Statements (`control_flow/`)
- [`block_statement.md`](spec--statements--control_flow--block_statement) — Lexical scope boundaries & ARC scope-exit cleanup
- [`variable_declaration.md`](spec--statements--control_flow--variable_declaration) — Frame slotting, primitives vs. reference types
- [`expression_statement.md`](spec--statements--control_flow--expression_statement) — Side-effect evaluation & temporary reference `DecRef`
- [`if_statement.md`](spec--statements--control_flow--if_statement) — Boolean predicate branching & short-circuit jumps
- [`while_statement.md`](spec--statements--control_flow--while_statement) — Pre-test loop iteration & loop context labels
- [`do_while_statement.md`](spec--statements--control_flow--do_while_statement) — Post-test single-pass guarantee
- [`for_statement.md`](spec--statements--control_flow--for_statement) — Induction variable scoping, step expressions, and iteration
- [`switch_statement.md`](spec--statements--control_flow--switch_statement) — Multi-way jump tables, case matching, and fall-through
- [`break_statement.md`](spec--statements--control_flow--break_statement) — Non-local escape & intermediate block ARC unwinding
- [`continue_statement.md`](spec--statements--control_flow--continue_statement) — Iteration advancement & intermediate block cleanup
- [`return_statement.md`](spec--statements--control_flow--return_statement) — Frame termination, return values, receiver/parameter cleanup
- [`throw_statement.md`](spec--statements--control_flow--throw_statement) — `std.Exception` hierarchy enforcement & cleanup trampolining
- [`try_catch_finally_statement.md`](spec--statements--control_flow--try_catch_finally_statement) — Exception matching tables, parameter binding, `finally` guarantees
- [`intrinsics.md`](spec--statements--control_flow--intrinsics) — Language intrinsics `assert` invariant validation and `exit` process termination

### Part IV: Expressions & Operators (`expressions/`)
- [`assignment_expression.md`](spec--statements--expressions--assignment_expression) — Lvalue mutations & ARC ownership transfers
- [`ternary_expression.md`](spec--statements--expressions--ternary_expression) — Inline lazy conditional expressions
- [`binary_expression.md`](spec--statements--expressions--binary_expression) — Arithmetic, relational, logical, and bitwise evaluation
- [`unary_expression.md`](spec--statements--expressions--unary_expression) — Prefix and postfix scalar operations
- [`cast_expression.md`](spec--statements--expressions--cast_expression) — Conversions and dynamic `CAST_CHECK`
- [`instanceof_expression.md`](spec--statements--expressions--instanceof_expression) — VTable runtime hierarchy querying
- [`new_instance_expression.md`](spec--statements--expressions--new_instance_expression) — Heap allocation and constructor dispatch
- [`array_creation_expression.md`](spec--statements--expressions--array_creation_expression) — Contiguous array buffer allocation
- [`array_access_expression.md`](spec--statements--expressions--array_access_expression) — Subscript indexing & runtime bounds checks
- [`array_literal_expression.md`](spec--statements--expressions--array_literal_expression) — Inline array literals (`[...]` and `{...}`)
- [`member_access_expression.md`](spec--statements--expressions--member_access_expression) — Property resolution & null checking
- [`method_call_expression.md`](spec--statements--expressions--method_call_expression) — Static & dynamic virtual VTable invocations
- [`identifier_expression.md`](spec--statements--expressions--identifier_expression) — Scope resolution (stack slot, property, global)
- [`literal_expression.md`](spec--statements--expressions--literal_expression) — Primitive immediates, strings, chars, and null
- [`function_pointer_expression.md`](spec--statements--expressions--function_pointer_expression) — First-class function pointers `ret(*)(params)` & static method references
- [`lambda_expression.md`](spec--statements--expressions--lambda_expression) — Anonymous functions `=>`, closures, and ARC environment captures
