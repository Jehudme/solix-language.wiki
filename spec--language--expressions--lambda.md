> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/language/expressions/lambda.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Lambda & Closure Expression

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/expressions.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs), [`crates/solix-compilation/src/phases/parser/parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/parser.rs), [`crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs), [`crates/solix-compilation/src/phases/emitter/closures.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/closures.rs), [`crates/solix-compilation/src/phases/emitter/emitter.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/emitter.rs), [`crates/solix-runtime/src/vm/fast.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-runtime/src/vm/fast.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

Lambda and closure expressions allow functions to be authored inline as first-class values—either as stateless callbacks without captured state or as stateful closures capturing variables from enclosing scopes—represented in the AST as `Expression::Lambda { span, captures, parameters, body }`. Every lambda evaluates semantically to a structural [Function Pointer](spec--language--expressions--function_pointer) type `RetType(*)(ParamTypes)`, allowing anonymous lambdas and named static/free function references to pass interchangeably through identical callback parameters, fields, and arrays.

At the syntactic layer, [`parse_primary`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/parser.rs) supports empty or explicit capture lists (`[]`, `[factor, this]`), parenthesized zero-, single-, or multi-parameter lists with optional parameter type annotations and optional `: ReturnType` suffixes, and either fat-arrow expression bodies (`=> expr`) or braced block bodies (`=> { ... }` or `{ ... }`). During semantic analysis, [`pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs) validates explicit captures (`E0201`), propagates expected `FunctionPointer` parameter and return types into untyped lambda signatures (`evaluate_lambda_with_expected`), and infers block return types across `return` statements (`lambda_stack`).

> [!IMPORTANT]
> Zero-capture lambdas never allocate on the [Virtual Heap](spec--runtime--memory--virtual_heap): during bytecode emission in [`closures.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/closures.rs) and [`emitter.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/emitter.rs), `OpCode::PackClosure` with `capture_count == 0` produces an unboxed `Value::FnPtr(lambda_id)` register value directly, whereas `capture_count > 0` allocates a `BlockTag::Closure` environment block managed by Automatic Reference Counting (ARC) and traced by the [Cycle Collector](spec--runtime--memory--cycle_collector).

When invoked through a variable, field, or expression, a lambda executes via `OpCode::CallCallable`, which branches in [`fast.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-runtime/src/vm/fast.rs) between zero-overhead `Value::FnPtr` dispatch and `BlockTag::Closure` environment activation (`CallFrame::active_closure`), unpacking captured registers at lambda entry via `OpCode::UnpackCaptures`.

## Syntax and Lexical Grammar

Lambdas are parsed as primary expressions in [`parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/parser.rs) with lookahead disambiguation separating `(params) => body` from grouped expressions `(expr)`, tuples `(first_item, second_item)`, and C-style casts `(TargetType)expr`, and separating `[captures](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/language/expressions/params) => body` from [Array Literals](spec--language--expressions--array_literal).

```ebnf
lambda_expr      ::= [ "[" [ ident_list ] "]" ] "(" [ lambda_params ] ")" [ ":" type_annotation ] lambda_tail ;
ident_list       ::= identifier { "," identifier } ;
lambda_params    ::= lambda_param { "," lambda_param } ;
lambda_param     ::= [ type_annotation ] identifier ;
lambda_tail      ::= "=>" ( block_statement | expression )
                   | block_statement ;
```

In [`lexer.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/lexing/lexer.rs), empty `[]` scans as `TokenKind::PunctuationArrayBrackets`; when immediately followed by `(`, `parse_primary` parses a lambda with an empty `captures` vector. When `[` (`PunctuationOpenBracket`) is encountered, `is_lambda_with_captures_lookahead()` scans forward to the matching `]` (aborting on `;`, `{`, `}`, or EOF) and checks whether `(` follows `]`; if so, `parse_lambda_with_captures()` reads comma-separated capture identifiers (`E0102` `ExpectedIdentifier` if non-identifier, `E0163` `ExpectedCloseBracket` if unclosed).

When `(` (`PunctuationOpenParen`) begins a primary expression, `()` followed by `=>` parses as a zero-parameter lambda (`()` without `=>` fails with `E0103` `ExpectedExpression`). Otherwise, `is_lambda_lookahead()` scans to the matching `)` to see if `=>` follows; if not, single-identifier `(param_name) => body` is also recognized after parsing `first_expr` followed by `)` and `=>`. Inside `parse_lambda_parameters()`, each parameter parses as `type_annotation identifier` whenever `is_type_start` holds and the next token is `Identifier`, or as an untyped `identifier` otherwise (note that lambda parameters never accept default values or variadic `...` modifiers). After parameters, an optional `: type_annotation` return suffix is accepted by the grammar, and `lambda_tail` requires either `=>` (followed by a block or expression) or an immediate `{` block; omitting both triggers `E0109` (`ExpectedLambdaArrow`) in [Parser Errors](spec--compilation--diagnostics--parser_errors).

## Contextual Rules, Modifiers, and Type Semantics

Pass 3 validates capture lists and computes lambda signatures inside `validate_lambda_captures()` and `evaluate_lambda_with_expected()` in [`pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs). Each identifier listed inside `[captures]` is checked against the enclosing scope: capturing `this` inside a [`static`](spec--language--modifiers--static) method or outside any class triggers `E0201` (`UndefinedSymbol` — `"Cannot capture 'this' outside of an instance method"`), and any capture name absent from `SymbolTable::resolve_symbol` triggers `E0201` (`UndefinedSymbol` — `"Undefined capture variable: ..."`).

> [!NOTE]
> Contextual type propagation applies automatically whenever a lambda appears as the initializer of a typed local variable (`int32(*)(int32) scale = ...`), the right-hand side of an assignment (`handler = ...`), or a typed return value. Under contextual typing, untyped parameters inherit the expected `Type::FunctionPointer` parameter type at the matching position rather than defaulting to `int32`.

When no expected `Type::FunctionPointer` is supplied (or when a parameter position exceeds the expected parameter list), untyped parameters default to `int32`. For expression-body lambdas (`=> expr`), Pass 3 evaluates `expr` inside the lambda's parameter scope; if an expected return type was provided and `expr` resolves to `void` or `Error`, it adopts the expected return type, otherwise using `expr`'s evaluated type. For block-body lambdas (`=> { ... }` or `{ ... }`), Pass 3 pushes a `LambdaContext` onto `self.lambda_stack` and type-checks the block against `current_method_return_type` set to the expected return type (if any); without an expected return type, the lambda's return type resolves to the first non-`Error` `return` expression recorded in `lambda_stack`, defaulting to `void` when no value is returned.

The resulting semantic type of every lambda is `Type::FunctionPointer { return_type, parameter_types }`, which follows structural assignability in [`types.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-common/src/types.rs): parameter arities must match, return types are covariant, and parameter types are contravariant. Because `Expression::Lambda` is not a compile-time constant expression (`is_constant_expression() == false`), lambdas cannot initialize [`const`](spec--language--modifiers--const) bindings (`E0287`), and because `Expression::Lambda` is not in `is_valid_statement_expression()`, an uninvoked standalone lambda statement such as `(int32 item_val) => item_val + 1;` fails with `E0324` (`InvalidExpressionStatement`) in [Binder Errors](spec--compilation--diagnostics--binder_errors). Immediately invoked lambdas such as `((int32 item_val) => item_val + 1)(5)` parse as `Expression::MethodCall` around `Expression::Lambda` and are valid.

## Ownership, Lowering, and Runtime Behavior

During bytecode generation, [`closures.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/closures.rs) computes the complete set of captured variables via `find_free_variables()`, combining any valid identifiers from explicit `[captures]` with implicit free variables referenced anywhere inside the lambda expression or block body (recursively traversing nested expressions, statements, control flow, and nested lambdas while excluding lambda parameters and inner locals) that exist in `outer_allocator.lookup_local()`, then sorting and deduplicating the resulting capture list.

> [!TIP]
> Even if you write `()` without `[captures]`, referencing an enclosing local inside the lambda body automatically promotes that local into the sorted capture set in `find_free_variables()`, whereas a lambda that references only parameters, globals, static methods, or constants stays zero-capture and avoids heap allocation.

Each lambda is synthesized by `synthesize_lambda_function_with_context()` into a standalone `CompiledFunction` named `@lambda_<id>` (qualified with the enclosing `package` prefix when present) and appended to `synthesized_functions`. At the lambda's allocation site in [`emitter.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/emitter.rs), if `captured_vars` is empty, the emitter emits `OpCode::PackClosure(dst, lambda_id, 0, 0)`. If `captured_vars` is non-empty, it allocates a contiguous temporary register window `cap_base`, copies each captured outer local into `cap_base + index` via `OpCode::Mov`, emits `OpCode::PackClosure(dst, lambda_id, cap_base, capture_count)`, and frees the window. Because `is_reference_expr()` returns `true` and `is_borrowed_reference()` returns `false` for `Expression::Lambda`, owning variables track the closure under [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion).

At runtime in [`fast.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-runtime/src/vm/fast.rs), `OpCode::PackClosure` produces `Value::FnPtr(target_lambda_id)` when `cap_count == 0`, allocating zero heap memory. When `cap_count > 0`, `execute_pack_closure_heap` allocates `8 + cap_count * 16` bytes on the [Virtual Heap](spec--runtime--memory--virtual_heap) tagged `BlockTag::Closure` (`CLOSURE_HEADER_PAYLOAD_SIZE = 8` in [`closure.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-runtime/src/objects/closure.rs)), writes `target_lambda_id` (`u32` at `+0`) and `cap_count` (`u32` at `+4`), writes each capture as a 16-byte `(tag_raw, payload_raw)` slot (`to_tagged_parts()`), and calls `inc_ref` on every captured `Value::Ref`. Note that captures store value snapshots of the outer registers at closure creation time—mutating a primitive local inside the closure updates the unpacked register inside that invocation rather than mutating the outer stack slot, while captured reference objects share the underlying heap instance via ARC.

Inside the synthesized `@lambda_<id>` function, if `!captured_vars.is_empty()`, the prologue emits `OpCode::UnpackCaptures(0, 0, capture_base, capture_count)` reading from `CallFrame::active_closure` (populated by `OpCode::CallCallable`), and for any reference capture that is reassigned inside a block body (`unsafe_non_null_locals` + `capture_may_be_reference`), `closures.rs` emits `OpCode::IncRef` and tracks the register for scope-exit `DecRef` so overwriting the local parameter (`captured_obj = null;`) never drops the closure environment's own capture reference prematurely. When the closure's reference count drops to zero, the deallocator releases every captured `Value::Ref` stored in its 16-byte capture cells, and the [Cycle Collector](spec--runtime--memory--cycle_collector) traces `BlockTag::Closure` blocks (`can_contain_references(BlockTag::Closure) == true`) to reclaim self-referential closures safely.

## Verified Examples and Anti-Patterns

The valid program below demonstrates stateless zero-capture lambdas, explicit and implicit capture closures, block-body lambdas, contextual parameter type inference, and calling a lambda stored in a local variable and passed to a higher-order method.

```solix
package app.lambda_demo;

import solix.io.Console;

public class Main {
    public static int32 apply_twice(int32 start_value, int32(*)(int32) transform) {
        return transform(transform(start_value));
    }

    public static int32 main() {
        int32(*)(int32) increment = (input_val) => input_val + 1;

        int32 multiplier = 3;
        int32(*)(int32) scale = [multiplier](int32 sample_val) => {
            int32 product = sample_val * multiplier;
            return product;
        };

        int32 first_result = Main::apply_twice(5, increment);
        int32 second_result = scale(first_result);
        Console::println(second_result);
        return 0;
    }
}
```

The anti-pattern below illustrates invalid lambda syntax and semantics: missing `=>` or block body (`E0109`), capturing `this` inside a `static` method (`E0201`), capturing an undefined identifier (`E0201`), assigning a lambda to a `const` variable (`E0287`), and leaving an uncalled lambda as a standalone statement (`E0324`).

```solix
// Anti-Pattern: missing arrow, invalid static 'this' capture, undefined capture, const & bare stmt
package app.lambda_invalid;

public class Main {
    public static int32 main() {
        // int32(*)(int32) broken_syntax = (int32 val) val + 1;    // E0109: ExpectedLambdaArrow
        int32(*)(int32) bad_this = [this](int32 val) => val;       // E0201: UndefinedSymbol (static 'this')
        int32(*)(int32) missing_cap = [ghost](int32 val) => val;   // E0201: UndefinedSymbol ('ghost')
        // const int32(*)(int32) const_fn = (int32 val) => val;    // E0287: InvalidExpressionInConstantContext
        (int32 val) => val * 2;                                    // E0324: InvalidExpressionStatement
        return bad_this(1) + missing_cap(1);
    }
}
```

All five errors are detected statically during parsing or Pass 3 type checking before bytecode generation.

---

## References

### Uses / Redirects To
- [Function Pointer Expression (`RetType(*)(ParamTypes)`)](spec--language--expressions--function_pointer) — Defines the structural callable type shared by lambdas and named function references.
- [Function & Method Call Expression](spec--language--expressions--call) — Documents invocation lowering via `OpCode::CallCallable`.
- [Array Literal Expression (`[first_item, second_item]`)](array_literal.md) — Explains `[captures](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/language/expressions/params)` vs `[elements]` parser lookahead disambiguation.
- [Closure & Lambda Lowering](spec--compilation--pipeline--emitter--closures) — Details `find_free_variables()` capture analysis and `@lambda_<id>` synthesis.
- [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion) — Documents closure environment ownership and reassigned reference capture protection.
- [Cycle Collector](spec--runtime--memory--cycle_collector) — Explains `BlockTag::Closure` cycle tracing for self-referential closures.
- [Call Frames](spec--runtime--execution--call_frames) — Documents `CallFrame::active_closure` propagation on `OpCode::CallCallable`.

### Used By / Referenced From
- [Expressions Index](spec--language--expressions--README) — Parent catalog of all Solix expression forms.
- [Expression Statement](spec--language--statements--expression_statement) — Explains why bare lambda expressions fail with `E0324`.
- [Runtime ISA](spec--runtime--execution--isa) — Specifies `OpCode::PackClosure`, `OpCode::UnpackCaptures`, and `OpCode::CallCallable`.
