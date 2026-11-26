> **Documentation Snapshot:** Published for **Solix v3.0.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.0.1/docs/wiki/keywords/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Solix Keyword Reference

This reference documents every reserved keyword in the Solix programming language. Keywords are identifiers that have special syntactic and semantic meaning to the compiler and may not be used as user-defined names. Each entry links to a dedicated page describing the keyword's grammar, semantics, compiler rules, code examples, and common pitfalls.

Solix keywords are divided into four categories:

- **Control Flow** — keywords that alter the execution path of a program
- **Declarations** — keywords that introduce new named entities (types, packages, imports)
- **Modifiers** — keywords that qualify declarations with visibility, storage, or behaviour annotations
- **Expressions** — keywords that appear within expressions to construct, test, or reference values

---

## Full Alphabetical Index

| Keyword | Category | Brief Description |
|---------|----------|-------------------|
| [`abstract`](wiki--keywords--modifiers--abstract) | Modifier | Marks a class or method as abstract; cannot be instantiated directly |
| [`alias`](wiki--keywords--declarations--alias) | Declaration | Introduces a type alias for an existing type |
| [`break`](wiki--keywords--control_flow--break) | Control Flow | Exits the nearest enclosing loop or `switch` statement |
| [`case`](wiki--keywords--control_flow--case) | Control Flow | Labels a branch inside a `switch` statement |
| [`catch`](wiki--keywords--control_flow--catch) | Control Flow | Catches an exception thrown within a preceding `try` block |
| [`class`](wiki--keywords--declarations--class) | Declaration | Declares a reference type with fields, methods, and optional inheritance |
| [`const`](wiki--keywords--modifiers--const) | Modifier | Declares a compile-time constant value |
| [`continue`](wiki--keywords--control_flow--continue) | Control Flow | Skips the rest of the current loop iteration and re-evaluates the loop condition |
| [`default`](wiki--keywords--control_flow--default) | Control Flow | Provides the fallback branch in a `switch` statement |
| [`do`](wiki--keywords--control_flow--do) | Control Flow | Begins a post-condition loop whose body executes at least once |
| [`else`](wiki--keywords--control_flow--else) | Control Flow | Provides an alternative branch when an `if` condition is false |
| [`enum`](wiki--keywords--declarations--enum) | Declaration | Declares an enumeration type with named constant values |
| [`extends`](wiki--keywords--expressions--extends) | Expression | Specifies that a class inherits from a superclass or an interface extends another interface |
| [`finally`](wiki--keywords--control_flow--finally) | Control Flow | Defines a block that runs unconditionally after a `try`/`catch` sequence |
| [`for`](wiki--keywords--control_flow--for) | Control Flow | Classical three-part counted loop (`init; condition; step`) |
| [`if`](wiki--keywords--control_flow--if) | Control Flow | Conditionally executes a block when an expression evaluates to `true` |
| [`implements`](wiki--keywords--expressions--implements) | Expression | Declares that a class conforms to one or more interfaces |
| [`import`](wiki--keywords--declarations--import) | Declaration | Brings an external package, class, or wildcard into the current compilation unit |
| [`inline`](wiki--keywords--modifiers--inline) | Modifier | Hints to the compiler that a method body should be inlined at call sites |
| [`instanceof`](wiki--keywords--expressions--instanceof) | Expression | Tests whether an object is an instance of a particular type at runtime |
| [`interface`](wiki--keywords--declarations--interface) | Declaration | Declares a purely abstract contract that classes may implement |
| [`internal`](wiki--keywords--modifiers--internal) | Modifier | Restricts visibility to the current package |
| [`native`](wiki--keywords--modifiers--native) | Modifier | Marks a method whose implementation is provided by native/platform code |
| [`new`](wiki--keywords--expressions--new) | Expression | Allocates and initialises a new heap object |
| [`operator`](wiki--keywords--expressions--operator) | Expression | Declares an operator overload method for a class |
| [`override`](wiki--keywords--modifiers--override) | Modifier | Asserts that a method replaces a virtual method from a superclass |
| [`package`](wiki--keywords--declarations--package) | Declaration | Declares the package namespace for the current source file |
| [`private`](wiki--keywords--modifiers--private) | Modifier | Restricts visibility to the declaring class only |
| [`protected`](wiki--keywords--modifiers--protected) | Modifier | Restricts visibility to the declaring class and its subclasses |
| [`public`](wiki--keywords--modifiers--public) | Modifier | Makes a declaration accessible from any compilation unit |
| [`return`](wiki--keywords--control_flow--return) | Control Flow | Exits the current method and optionally returns a value to the caller |
| [`sizeof`](wiki--keywords--expressions--sizeof) | Expression | Returns the byte size of a primitive type, class instance, or heap object |
| [`static`](wiki--keywords--modifiers--static) | Modifier | Associates a member with the class itself rather than with instances |
| [`super`](wiki--keywords--expressions--super) | Expression | Refers to the immediate superclass; used to call parent constructors or methods |
| [`switch`](wiki--keywords--control_flow--switch) | Control Flow | Multi-way branch that dispatches on the value of an expression |
| [`this`](wiki--keywords--expressions--this) | Expression | Refers to the current object instance within an instance method or constructor |
| [`throw`](wiki--keywords--control_flow--throw) | Control Flow | Raises an exception and transfers control to the nearest matching `catch` block |
| [`try`](wiki--keywords--control_flow--try) | Control Flow | Begins a guarded block where exceptions are caught |
| [`virtual`](wiki--keywords--modifiers--virtual) | Modifier | Marks a method as dynamically dispatched and overridable in subclasses |
| [`weak`](wiki--keywords--modifiers--weak) | Modifier | Declares a non-owning reference for breaking ARC retain cycles |
| [`while`](wiki--keywords--control_flow--while) | Control Flow | Repeats a block as long as a condition remains `true` |

---

## Category Navigation

- 📁 [Control Flow](https://github.com/Jehudme/solix-language/blob/v3.0.1/docs/wiki/keywords/control_flow) — `if`, `else`, `while`, `do`, `for`, `switch`, `case`, `default`, `break`, `continue`, `return`, `try`, `catch`, `finally`, `throw`
- 📁 [Declarations](https://github.com/Jehudme/solix-language/blob/v3.0.1/docs/wiki/keywords/declarations) — `class`, `interface`, `enum`, `package`, `import`, `alias`
- 📁 [Modifiers](https://github.com/Jehudme/solix-language/blob/v3.0.1/docs/wiki/keywords/modifiers) — `public`, `private`, `protected`, `internal`, `static`, `inline`, `native`, `const`, `virtual`, `override`, `weak`, `abstract`
- 📁 [Expressions](https://github.com/Jehudme/solix-language/blob/v3.0.1/docs/wiki/keywords/expressions) — `new`, `super`, `this`, `instanceof`, `sizeof`, `operator`, `extends`, `implements`
