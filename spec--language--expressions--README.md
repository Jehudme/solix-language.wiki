> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/expressions/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Expressions Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/expressions.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/expressions.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Index of all 21 value-producing expressions and operator precedence groups in Solix.

## Expression Forms

| Expression | Purpose |
| :--- | :--- |
| [Literal Expressions](spec--language--expressions--literal) | Numeric (`42`, `0xFF`, `0b1010`, `3.14`), `string`, `char`, `bool` (`true`/`false`), and `null` constants. |
| [Identifier Expression](spec--language--expressions--identifier) | Refers to an in-scope local parameter, variable, field, class, enum, or `super` symbol. |
| [Unary Expressions](spec--language--expressions--unary) | Prefix logical/bitwise/numeric negation (`!`, `-`, `+`, `~`, `++`, `--`) and postfix `++` / `--`. |
| [Binary Expressions](spec--language--expressions--binary) | Precedence-ordered arithmetic (`+`, `-`, `*`, `/`, `%`), shifts (`<<`, `>>`, `>>>`), bitwise (`&`, `|`, `^`), comparison (`==`, `!=`, `<`, `<=`, `>`, `>=`), and short-circuit logical (`&&`, `||`) operators. |
| [Assignment Expressions](spec--language--expressions--assignment) | Right-associative value store to mutable local/field/array targets (`=`, `+=`, `-=`, `*=`, `/=`, `%=`); rejected on `const` targets. |
| [Ternary Conditional Expression](spec--language--expressions--ternary) | Short-circuit conditional expression `cond ? true_branch : false_branch` requiring compatible branch types. |
| [Explicit Cast Expression](spec--language--expressions--cast) | Explicit compile-time/runtime checked type conversion `cast(expr, TargetType)` for scalar widening/narrowing or class downcasting (traps on invalid runtime downcast). |
| [Instanceof Expression](spec--language--expressions--instanceof) | Evaluates at runtime (`bool`) whether an object reference implements `TargetType` interface or inherits from `TargetType` class. |
| [Sizeof Expression](spec--language--expressions--sizeof) | Returns compile-time byte storage size (`int32`) of a primitive type or value layout (`sizeof(Type)`). |
| [Default Value Expression](spec--language--expressions--default) | Produces the canonical zero/null default value for any type annotation (`default(int32)` -> `0`, `default(string)` -> `null`). |
| [Function & Method Call Expression](spec--language--expressions--call) | Invokes free functions, instance methods, static methods, generic calls (`fn<Type>(args)`), closures, or function pointers. |
| [Instance Member Access (`.`)](spec--language--expressions--member_access) | Accesses an instance field or method on an object expression; compiler enforces `E02xx` (`StaticAccessViaDot`) if used on `static` or `enum` members. |
| [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution) | Accesses namespace paths, static fields, static methods, or enum variants via `Owner::member`; compiler rejects instance access via `::`. |
| [Object Instantiation (`new Class(args)`)](spec--language--expressions--instantiation) | Allocates a new `VirtualHeap` object initialized to `rc = 1` and invokes the matching constructor. |
| [`this` Receiver Expression](spec--language--expressions--this) | Refers to the active instance object inside constructors, destructors, instance methods, and operators (disallowed in `static` methods). |
| [`super` Base Class Reference](spec--language--expressions--super) | Invokes superclass constructor (`: super(args)`) or overridden superclass method implementation (`super.method(args)`); invalid if class has no `extends` superclass. |
| [Array Creation Expression (`new Type[len]`)](array_creation.md) | Allocates a zero-initialized heap `ArrayRef` of length `len` (`int32 >= 0`, traps on negative size with `R0003`/`R0004`). |
| [Array Literal Expression (`[a, b, c]`)](array_literal.md) | Allocates and populates a homogeneous `Type[]` heap array inferred from element types or target context. |
| [Array & String Indexing (`arr[idx]`)](array_access.md) | Reads or writes (when LHS of assignment) indexed array elements or reads string `char` elements with runtime bounds checks (`R0004`). |
| [Function Pointer Expression](spec--language--expressions--function_pointer) | Typed uncaptured callable value matching `Ret(*)(Params)` syntax; passes function index without heap closure allocation. |
| [Lambda & Closure Expression](spec--language--expressions--lambda) | Anonymous inline callable `[captures](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/expressions/params) => expr_or_block` or `(params) => expr`; zero-capture lambdas encode as allocation-free `Value::FnPtr`. |

---

## References

### Uses / Redirects To
- [Literal Expressions](spec--language--expressions--literal) — Numeric (`42`, `0xFF`, `0b1010`, `3.14`), `string`, `char`, `bool` (`true`/`false`), and `null` constants.
- [Identifier Expression](spec--language--expressions--identifier) — Refers to an in-scope local parameter, variable, field, class, enum, or `super` symbol.
- [Unary Expressions](spec--language--expressions--unary) — Prefix logical/bitwise/numeric negation (`!`, `-`, `+`, `~`, `++`, `--`) and postfix `++` / `--`.
- [Binary Expressions](spec--language--expressions--binary) — Precedence-ordered arithmetic (`+`, `-`, `*`, `/`, `%`), shifts (`<<`, `>>`, `>>>`), bitwise (`&`, `|`, `^`), comparison (`==`, `!=`, `<`, `<=`, `>`, `>=`), and short-circuit logical (`&&`, `||`) operators.
- [Assignment Expressions](spec--language--expressions--assignment) — Right-associative value store to mutable local/field/array targets (`=`, `+=`, `-=`, `*=`, `/=`, `%=`); rejected on `const` targets.
- [Ternary Conditional Expression](spec--language--expressions--ternary) — Short-circuit conditional expression `cond ? true_branch : false_branch` requiring compatible branch types.
- [Explicit Cast Expression](spec--language--expressions--cast) — Explicit compile-time/runtime checked type conversion `cast(expr, TargetType)` for scalar widening/narrowing or class downcasting (traps on invalid runtime downcast).
- [Instanceof Expression](spec--language--expressions--instanceof) — Evaluates at runtime (`bool`) whether an object reference implements `TargetType` interface or inherits from `TargetType` class.
- [Sizeof Expression](spec--language--expressions--sizeof) — Returns compile-time byte storage size (`int32`) of a primitive type or value layout (`sizeof(Type)`).
- [Default Value Expression](spec--language--expressions--default) — Produces the canonical zero/null default value for any type annotation (`default(int32)` -> `0`, `default(string)` -> `null`).
- [Function & Method Call Expression](spec--language--expressions--call) — Invokes free functions, instance methods, static methods, generic calls (`fn<Type>(args)`), closures, or function pointers.
- [Instance Member Access (`.`)](spec--language--expressions--member_access) — Accesses an instance field or method on an object expression; compiler enforces `E02xx` (`StaticAccessViaDot`) if used on `static` or `enum` members.
- [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution) — Accesses namespace paths, static fields, static methods, or enum variants via `Owner::member`; compiler rejects instance access via `::`.
- [Object Instantiation (`new Class(args)`)](spec--language--expressions--instantiation) — Allocates a new `VirtualHeap` object initialized to `rc = 1` and invokes the matching constructor.
- [`this` Receiver Expression](spec--language--expressions--this) — Refers to the active instance object inside constructors, destructors, instance methods, and operators (disallowed in `static` methods).
- [`super` Base Class Reference](spec--language--expressions--super) — Invokes superclass constructor (`: super(args)`) or overridden superclass method implementation (`super.method(args)`); invalid if class has no `extends` superclass.
- [Array Creation Expression (`new Type[len]`)](array_creation.md) — Allocates a zero-initialized heap `ArrayRef` of length `len` (`int32 >= 0`, traps on negative size with `R0003`/`R0004`).
- [Array Literal Expression (`[a, b, c]`)](array_literal.md) — Allocates and populates a homogeneous `Type[]` heap array inferred from element types or target context.
- [Array & String Indexing (`arr[idx]`)](array_access.md) — Reads or writes (when LHS of assignment) indexed array elements or reads string `char` elements with runtime bounds checks (`R0004`).
- [Function Pointer Expression](spec--language--expressions--function_pointer) — Typed uncaptured callable value matching `Ret(*)(Params)` syntax; passes function index without heap closure allocation.
- [Lambda & Closure Expression](spec--language--expressions--lambda) — Anonymous inline callable `[captures](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/expressions/params) => expr_or_block` or `(params) => expr`; zero-capture lambdas encode as allocation-free `Value::FnPtr`.
- [Static Type System](spec--language--types) — Expression result typing.

### Used By / Referenced From
- [Language Specs Index](spec--language--README) — Parent index.
- [Expression Statement](spec--language--statements--expression_statement) — Evaluates side-effecting expressions.
- [Control Flow Index](spec--language--statements--control_flow--README) — Predicate & value subexpressions.
