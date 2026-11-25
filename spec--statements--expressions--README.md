> **Documentation Snapshot:** Published for **Solix v2.0.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v2.0.1/docs/spec/statements/expressions/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Expression Specifications

Evaluation order, type coercion rules, and 64-bit register bytecode lowering for Solix expressions.

- [`assignment_expression.md`](spec--statements--expressions--assignment_expression) — Lvalue mutation and ARC ownership transitions
- [`binary_expression.md`](spec--statements--expressions--binary_expression) — Arithmetic, relational, logical, and bitwise operators
- [`unary_expression.md`](spec--statements--expressions--unary_expression) — Prefix and postfix unary operators
- [`ternary_expression.md`](spec--statements--expressions--ternary_expression) — Lazy conditional selection expressions
- [`cast_expression.md`](spec--statements--expressions--cast_expression) — Explicit numeric casts and runtime class downcasts
- [`instanceof_expression.md`](spec--statements--expressions--instanceof_expression) — Runtime VTable hierarchy checks
- [`new_instance_expression.md`](spec--statements--expressions--new_instance_expression) — Object heap allocation and constructor calls
- [`array_creation_expression.md`](spec--statements--expressions--array_creation_expression) — Typed array allocation on the virtual heap
- [`array_access_expression.md`](spec--statements--expressions--array_access_expression) — Bounds-checked element indexing
- [`array_literal_expression.md`](spec--statements--expressions--array_literal_expression) — Inline array literal initialization
- [`member_access_expression.md`](spec--statements--expressions--member_access_expression) — Instance field access and static `::` resolution
- [`method_call_expression.md`](spec--statements--expressions--method_call_expression) — Direct, virtual, and interface call lowering
- [`identifier_expression.md`](spec--statements--expressions--identifier_expression) — Lexical variable and symbol resolution
- [`literal_expression.md`](spec--statements--expressions--literal_expression) — Numeric, string, character, boolean, and `null` literals
- [`function_pointer_expression.md`](spec--statements--expressions--function_pointer_expression) — First-class function pointer values
- [`lambda_expression.md`](spec--statements--expressions--lambda_expression) — Anonymous functions, closure packing, and ARC captures
