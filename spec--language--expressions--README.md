> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/language/expressions/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Expressions Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/expressions.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs), [`crates/solix-compilation/src/phases/parser/parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/parser.rs), [`crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs), [`crates/solix-compilation/src/phases/emitter/emitter.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/emitter/emitter.rs) |
| **Last Verified** | `2026-12-04` |

## Summary

The Expressions subsystem specifies all `21` value-producing syntactic forms in Solix together with the `15`-tier operator precedence ladder, associativity rules, strict left-to-right evaluation order, and static typing contracts that govern computation inside executable code blocks. Every expression resolves deterministically at compile time to a concrete type in the [Static Type System](spec--language--types), spanning literals and identifier lookups, unary and binary operators, assignments, explicit conversions, object and array allocations, member and static scope lookups, and first-class callables.

Solix designs its expression grammar around unambiguous operator separation, strict left-to-right operand evaluation, and explicit value-versus-reference lifetimes. Rather than overloading a single dot operator for namespaces, enums, static members, and instance fields, Solix partitions static/namespace resolution (`::`) cleanly from instance member access (`.`). Numeric scalars are unboxed value types governed by lossless widening and contextual literal narrowing rather than implicit lossy promotions, while standalone expression statements must produce an observable side effect (`E0324`) as specified in [Expression Statement](spec--language--statements--expression_statement). Expression nesting is bounded to a maximum depth of `32` (`E0148`).

> [!IMPORTANT]
> When an expression appears directly as a statement inside a block, it **MUST** produce an observable side effect (call, assignment, `new` allocation, array creation, prefix/postfix `++`/`--`, or a ternary conditional whose both arms carry side effects); standalone pure expressions fail compilation with `E0324` (`InvalidExpressionStatement`).

> [!NOTE]
> **Compiler & Runtime Lowering:** Expression parsing, Pass 3 semantic type resolution, definite-assignment validation (`E0272`), and immutability enforcement (`E0210`, `E0253`) are detailed in the [Parser Pipeline Stage](spec--compilation--pipeline--parser) and [Binder Type Checking](spec--compilation--pipeline--binder--type_checking). Register lowering, ARC barrier placement, and VM opcode dispatch are specified in the [Bytecode Emitter](spec--compilation--pipeline--emitter--bytecode_emitter), [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion), and the [Runtime VM ISA](spec--runtime--execution--isa).

## Operator Precedence & Associativity

Solix evaluates expression operators across `15` precedence tiers ordered below from **highest (`1`, tightest binding)** to **lowest (`15`, loosest binding)**. Within any binary or postfix chain, operands evaluate strictly left-to-right unless short-circuiting (`&&`, `||`, `?:`) skips an unevaluated branch.

| Precedence | Category | Operators | Associativity | Operand Types |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Primary Atoms | literals, identifiers, `this`, `super`, `(expr)`, `(a, b)`, `[a, b]`, `new`, `cast(e, T)`, `sizeof(T)`, `default(T)`, lambdas | Non-associative | Any valid expression or type annotation per construct |
| **2** | Postfix | `()`, `<Types>()`, `.`, `::`, `[]`, postfix `++`, `--` | Left-to-right | Callables, objects, namespaces/types, arrays/tuples/strings, mutable numeric l-values |
| **3** | Prefix Unary | `!`, `-`, `+`, `~`, prefix `++`, `--` | Right-to-left | `bool` (`!`), numeric (`-`, `+`, mutable l-value `++`/`--`), integer (`~`), or class operator overload |
| **4** | Multiplicative | `*`, `/`, `%` | Left-to-right | Numeric primitives or class operator overload (`@op_*`, `@op_/`, `@op_%`) |
| **5** | Additive | `+`, `-` | Left-to-right | Numeric primitives, `string` concatenation (`+` with either side `string`), or class operator overload |
| **6** | Bitwise Shift | `<<`, `>>` | Left-to-right | Integer primitives (`int8`..`int64`, `uint8`..`uint64`); `E0288` on non-integers |
| **7** | Relational & Type Test | `<`, `<=`, `>`, `>=`, `instanceof` | Left-to-right | Numeric pairs, `char` pairs, or class overload (`<`..`>=`); reference/tuple element + nominal type (`instanceof`) |
| **8** | Equality | `==`, `!=` | Left-to-right | Scalars, strings (value equality), matching enums, references/null (identity), or class operator overload |
| **9** | Bitwise AND | `&` | Left-to-right | Integer primitives (`int8`..`int64`, `uint8`..`uint64`); `E0288` on non-integers |
| **10** | Bitwise XOR | `^` | Left-to-right | Integer primitives (`int8`..`int64`, `uint8`..`uint64`); `E0288` on non-integers |
| **11** | Bitwise OR | `\|` | Left-to-right | Integer primitives (`int8`..`int64`, `uint8`..`uint64`); `E0288` on non-integers |
| **12** | Logical AND | `&&` | Left-to-right (short-circuit) | `bool` operands; yields `bool` |
| **13** | Logical OR | `\|\|` | Left-to-right (short-circuit) | `bool` operands; yields `bool` |
| **14** | Ternary Conditional | `? :` | Right-to-left (short-circuit) | `bool` condition; compatible branch expression types |
| **15** | Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=` | Right-to-left | Mutable l-value target (identifier, field, or array element) and assignable RHS expression |

## Expression Forms

| Expression | Purpose |
| :--- | :--- |
| [Literal Expressions](spec--language--expressions--literal) | Numeric (`42`, `0xFF`, `0b1010`, `3.14`), `string`, `char`, `bool` (`true`/`false`), and `null` constants. |
| [Identifier Expression](spec--language--expressions--identifier) | Refers to an in-scope local parameter, variable, field, function, class, enum, or contextual `super` symbol. |
| [Unary Expressions](spec--language--expressions--unary) | Prefix logical, bitwise, and numeric operators (`!`, `-`, `+`, `~`, `++`, `--`) and postfix `++` / `--`. |
| [Binary Expressions](spec--language--expressions--binary) | Precedence-ordered arithmetic (`+`, `-`, `*`, `/`, `%`), shifts (`<<`, `>>`), bitwise (`&`, `\|`, `^`), comparison (`==`, `!=`, `<`, `<=`, `>`, `>=`), and short-circuit logical (`&&`, `\|\|`) operators. |
| [Assignment Expressions](spec--language--expressions--assignment) | Right-associative value store to mutable local, field, static, or array targets (`=`, `+=`, `-=`, `*=`, `/=`, `%=`); rejected on `const` and read-only targets. |
| [Ternary Conditional Expression](spec--language--expressions--ternary) | Short-circuit conditional expression `condition ? true_branch : false_branch` requiring compatible branch types. |
| [Explicit Cast Expression](spec--language--expressions--cast) | Explicit compile-time and runtime checked type conversion `cast(expr, TargetType)` for scalar conversions or class downcasting. |
| [Instanceof Expression](spec--language--expressions--instanceof) | Evaluates at runtime (`bool`) whether an object reference implements or inherits from `TargetType`. |
| [Sizeof Expression](spec--language--expressions--sizeof) | Returns the compile-time byte storage size (`int32`) of a primitive type or value layout (`sizeof(TargetType)`). |
| [Default Value Expression](spec--language--expressions--default) | Produces the canonical zero or `null` default value for any type annotation (`default(int32)` -> `0`, `default(string)` -> `null`). |
| [Function & Method Call Expression](spec--language--expressions--call) | Invokes free functions, instance methods, static methods, generic calls (`func_name<TargetType>(args)`), closures, or function pointers. |
| [Instance Member Access (`.`)](spec--language--expressions--member_access) | Accesses an instance field, `.length` property, tuple slot, or method on an object expression; enforces `E0226` (`StaticAccessViaDot`) if used on `static` fields. |
| [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution) | Accesses namespace paths, static fields, static methods, `const` class constants, or enum variants via `Owner::member`; rejects instance access via `::` (`E0227`, `E0263`). |
| [Object Instantiation (`new Class(args)`)](spec--language--expressions--instantiation) | Allocates a new ARC-managed object initialized with a strong reference count of `1` and invokes the matching constructor. |
| [`this` Receiver Expression](spec--language--expressions--this) | Refers to the active instance object inside constructors, destructors, instance methods, and operators (disallowed in `static` and free functions). |
| [`super` Base Class Reference](spec--language--expressions--super) | Invokes a superclass constructor (`: super(args)`) or overridden superclass method implementation (`super.method(args)`); invalid if class has no `extends` superclass. |
| [Array Creation Expression (`new Type[len]`)](array_creation.md) | Allocates a zero-initialized heap array of length `len` (`int32 >= 0`; negative compile-time constants fail with `E0299`, runtime faults trap with `R0004`). |
| [Array Literal Expression (`[first, second, third]`)](array_literal.md) | Allocates and populates a homogeneous `ElementType[]` heap array inferred from element types or target context. |
| [Array & String Indexing (`array[index]`)](array_access.md) | Reads or writes (when target of assignment or `++`/`--`) indexed array elements, tuple slots, or reads string `char` elements with runtime bounds checks (`R0004`). |
| [Function Pointer Expression](spec--language--expressions--function_pointer) | Typed uncaptured callable value matching `ReturnType(*)(ParamTypes)` syntax; references a function without heap closure allocation. |
| [Lambda & Closure Expression](spec--language--expressions--lambda) | Anonymous inline callable `[captures](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/language/expressions/params) => expr_or_block` or `(params) => expr`; zero-capture lambdas require no heap closure allocation. |

---

## References

### Uses / Redirects To
- [Literal Expressions](spec--language--expressions--literal) — Numeric, `string`, `char`, `bool`, and `null` constant parsing, contextual narrowing, and default typing.
- [Identifier Expression](spec--language--expressions--identifier) — Unqualified symbol resolution and definite assignment checks.
- [Unary Expressions](spec--language--expressions--unary) — Prefix and postfix unary operator precedence, numeric boundary rules, and mutation contracts.
- [Binary Expressions](spec--language--expressions--binary) — Precedence-ordered arithmetic, bitwise, comparison, and short-circuit logical operations.
- [Assignment Expressions](spec--language--expressions--assignment) — Right-associative simple and compound assignments with mutability and ARC rules.
- [Ternary Conditional Expression](spec--language--expressions--ternary) — Short-circuit conditional evaluation and branch type reconciliation.
- [Explicit Cast Expression](spec--language--expressions--cast) — Scalar conversion and runtime-checked reference downcasting semantics.
- [Instanceof Expression](spec--language--expressions--instanceof) — Dynamic nominal subtyping predicate semantics.
- [Sizeof Expression](spec--language--expressions--sizeof) — Compile-time byte-size evaluation for Solix types.
- [Default Value Expression](spec--language--expressions--default) — Canonical zero and `null` default value synthesis.
- [Function & Method Call Expression](spec--language--expressions--call) — Overload resolution, generic call instantiation, virtual dispatch, and callable invocation.
- [Instance Member Access (`.`)](spec--language--expressions--member_access) — Instance field, `.length`, tuple slot, and method lookup semantics.
- [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution) — Namespace, static member, `const` field, and enum variant resolution.
- [Object Instantiation (`new Class(args)`)](spec--language--expressions--instantiation) — Heap allocation, reference-count initialization, and constructor dispatch.
- [`this` Receiver Expression](spec--language--expressions--this) — Active instance receiver binding in constructors, destructors, instance methods, and operators.
- [`super` Base Class Reference](spec--language--expressions--super) — Superclass constructor chaining and non-virtual base method dispatch.
- [Array Creation Expression (`new Type[len]`)](array_creation.md) — Dynamic heap array allocation and length validation.
- [Array Literal Expression (`[first, second, third]`)](array_literal.md) — Inline homogeneous array allocation and element inference.
- [Array & String Indexing (`array[index]`)](array_access.md) — Indexed element read/write access across arrays, tuples, and strings.
- [Function Pointer Expression](spec--language--expressions--function_pointer) — Uncaptured callable pointer typing and structural variance.
- [Lambda & Closure Expression](spec--language--expressions--lambda) — Explicit-capture closure syntax, type inference, and lifetime rules.
- [Static Type System](spec--language--types) — Defines expression result typing, implicit widening, and assignability contracts.

### Used By / Referenced From
- [Language Specifications Index](spec--language--README) — Indexes expressions as one of the core normative divisions of the language specification.
- [Expression Statement](spec--language--statements--expression_statement) — Evaluates side-effecting expression forms and enforces `E0324` statement validity.
- [Control Flow Index](spec--language--statements--control_flow--README) — Consumes boolean predicates and value subexpressions inside branches, loops, switches, and returns.
