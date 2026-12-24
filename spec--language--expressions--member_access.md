> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/language/expressions/member_access.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Instance Member Access (`.`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/expressions.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs), [`crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The instance member access operator (`.`) reads or mutates an instance field, inspects built-in instance properties such as `.length` on strings, arrays, and tuples, or binds an instance method receiver in [`Expression::MemberAccess`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs) with `is_scope_resolution: false`. Rather than overloading a single dot operator across both runtime instance state and compile-time namespace or static paths, Solix reserves `.` exclusively for operations against an evaluated runtime receiver value while dedicating `::` ([Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution)) to namespace, class-static, and enum-variant lookups.

During parsing, `.` participates in the postfix precedence chain immediately after primary atoms and binds left-to-right alongside index subscripts (`[]`) and call argument lists (`(...)`). Notably, [`lexer.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/lexing/lexer.rs) inspects the byte following `.` on numeric literals so integer receivers like `42.abs()` tokenize `.` separately rather than scanning a malformed float, keeping postfix method chaining consistent across both primitives and reference instances. When a dot-accessed member is followed directly by argument parentheses, the parser folds the chain into `Expression::MethodCall` so [`call_normalization.md`](spec--compilation--pipeline--binder--call_normalization) and [`emitter.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/emitter.rs) can distinguish receiver-bound method invocations from bare field loads.

During semantic checking in [`pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs), the binder evaluates the receiver expression first, verifies that the target type permits instance member selection, and enforces the strict `.` versus `::` operator boundary. Attempting to read a `static` field or invoke a `static` method through an instance dot triggers `E0226` (`StaticAccessViaDot`) or `E0262` (`StaticMethodAccessViaInstance`), and the language server automatically offers a `.` to `::` quick-fix rewrite in [`code_actions.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-lsp/src/code_actions.rs).

> [!IMPORTANT]
> Instance member access requires an already-evaluated runtime receiver. Using `.` inside type annotations triggers `E0157` (`DotNotAllowedInTypePath`), while accessing `static` fields, `static` methods, or enum variants via `.` triggers `E0226` or `E0262`; consult [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution) and [Binder Errors](spec--compilation--diagnostics--binder_errors) for the exact diagnostic rules.

---

## Syntax and Lexical Grammar

Postfix member selection binds tighter than every unary and binary operator, associating left-to-right so chained projections (`order.customer.address`) parse as nested `MemberAccess` nodes whose inner `object` is evaluated before the outer field load.

```ebnf
member_access ::= postfix_expr "." identifier ;
```

Because `is_scope_resolution` is stored explicitly as `false` on the AST node, downstream passes never have to re-inspect token punctuation to distinguish `instance.field` from `Type::field`. When an invocation immediately follows (`receiver.method(arg_one)`), the parser constructs `Expression::MethodCall` instead while preserving the exact `is_scope_resolution: false` flag so static-versus-instance checks remain identical across fields and methods.

---

## Contextual Rules, Modifiers, and Type Semantics

Semantic validation in [`pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs) resolves member access according to the receiver's canonical `Type`. For `Type::Class` receivers, lookup walks the inheritance chain in `SymbolTable` honoring member visibility modifiers (`public`, `private`, `protected`, and `internal` defined under the [Modifiers Index](spec--language--modifiers--README)), rejecting inaccessible fields or methods at compile time. Attempting to read a `static` field through an instance dot emits `E0226` (`StaticAccessViaDot`), and calling a `static` method on an instance receiver emits `E0262` (`StaticMethodAccessViaInstance`).

For built-in aggregates, `.` exposes intrinsic read-only `.length` access on `Type::Array`, `Type::Tuple`, and `std.string` (`string`) values, evaluating to `int32` array/string/tuple length; writing to `.length` is rejected because it is not a mutable field l-value. On `weak` object fields, reading a field directly yields a strong or weak handle according to the field's declared type, while `const` instance fields forbid reassignment through `.` via [Assignment Expressions](spec--language--expressions--assignment).

---

## Ownership, Lowering, and Runtime Behavior

In the compiler backend ([Bytecode Emitter](spec--compilation--pipeline--emitter--bytecode_emitter)), the receiver expression is always evaluated strictly first into a temporary register before any field load or store instruction runs. For user class fields, the emitter reads the precomputed byte offset from [Class Memory Layout](spec--compilation--pipeline--binder--layout) (always aligned at byte offset `>= 8` past the 8-byte runtime `BlockHeader`) and emits `GetField` or `SetField`, whereas `.length` lowers to `ArrayLen` or string-length intrinsic opcodes.

If the loaded instance field is an ARC-managed reference type, loading it into a register increments its strong reference count via [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion) unless consumed in a borrowed read, and overwriting an ARC reference field via `receiver.field = next_value` releases the previous field target atomically inside the VM ([ARC Memory](spec--runtime--memory--arc)). Attempting to dereference a `null` receiver at runtime traps deterministically with `R0001`–band null-pointer/trap diagnostics documented in [Runtime Traps](spec--runtime--errors--runtime_traps), rather than corrupting memory.

---

## Verified Examples and Anti-Patterns

The valid example below initializes an instance field on a `Counter` class, reads it via `.` inside an instance method, and inspects `.length` on an array receiver while keeping static `Console::println` calls on `::`.

```solix
package app.member_demo;

import solix.io.Console;

public class Counter {
    public int32 current_total;

    public Counter(int32 start_value) {
        this.current_total = start_value;
    }

    public void add_delta(int32 delta_amount) {
        this.current_total += delta_amount;
    }
}

public class Main {
    public static int32 main() {
        Counter counter_obj = new Counter(10);
        counter_obj.add_delta(5);
        int32[] samples = [counter_obj.current_total, 20];
        Console::println("Total=" + counter_obj.current_total + ", Len=" + samples.length);
        return 0;
    }
}
```

Accessing a `static` method or `static` field through an instance `.` expression violates the `.` versus `::` split and fails during semantic binding:

```solix
package app.member_anti_pattern;

public class Config {
    public static int32 default_port = 8080;
}

public class Main {
    public static int32 main() {
        Config instance_cfg = new Config();
        // Anti-Pattern: static field accessed through `.` triggers E0226 (StaticAccessViaDot)
        return instance_cfg.default_port;
    }
}
```

---

## References

### Uses / Redirects To
- [Expressions Index](spec--language--expressions--README) — Surveys all 21 surface expression forms and their precedence hierarchy.
- [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution) — Specifies the companion `::` operator required for namespaces, static members, and enum variants.
- [Assignment Expressions](spec--language--expressions--assignment) — Defines mutable l-value rules when `.` appears on the left-hand side of `=`.
- [Class Memory Layout](spec--compilation--pipeline--binder--layout) — Details aligned field byte offsets (`>= 8`) consumed by `GetField` and `SetField`.
- [Binder Type Checking](spec--compilation--pipeline--binder--type_checking) — Implements `.` vs `::` visibility and receiver validation.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Catalogs `E0226` (`StaticAccessViaDot`) and `E0262` (`StaticMethodAccessViaStatic`).

### Used By / Referenced From
- [Expressions Index](spec--language--expressions--README) — Lists instance member access within postfix primary expressions.
- [Expression Statement](spec--language--statements--expression_statement) — Allows side-effecting method calls chained with `.` as standalone statements.
- [Language Architecture](architecture--language) — Anchors Solix's `.` vs `::` syntactic design rule.
