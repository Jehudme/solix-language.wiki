> **Documentation Snapshot:** Published for **Solix v3.12.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.12.0/docs/spec/language/expressions/identifier.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Identifier Expression

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/expressions.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs), [`crates/solix-compilation/src/phases/parser/parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/parser.rs), [`crates/solix-compilation/src/phases/binder/symbols.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/symbols.rs), [`crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs), [`crates/solix-compilation/src/phases/emitter/emitter.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/emitter.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

An identifier expression is a primary expression that names an in-scope local variable, formal parameter, package-level variable or function, imported type or alias, class, interface, enum, or one of the contextual receiver keywords (`this` and `super`). Inside the compiler AST ([`expressions.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs)), every standalone identifier parses into `Expression::Identifier { span }`, carrying solely a zero-copy byte [`Span`](spec--compilation--inputs--spans_and_tokens) pointing back into the immutable source buffer rather than an allocated `String`.

Solix intentionally separates lexical recognition from semantic symbol classification so a single uniform AST node handles local register bindings, imported symbols, first-class function values, static globals, and instance receivers without parser-stage symbol tables. During lexical scanning in [Lexer Pipeline Stage](spec--compilation--pipeline--lexer), `handle_identifier` scans ASCII alphanumeric and underscore sequences and checks the `58`-entry `KEYWORDS` table: reserved keywords such as `super` produce dedicated tokens (`TokenKind::KeywordSuper`), whereas user names and contextual identifiers (`this`, `true`, `false`, `null`, `cast`) produce `TokenKind::Identifier`. During `parse_primary` in [`parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/parser/parser.rs), `"true"`, `"false"`, `"null"`, and `"cast(...)"` specialize immediately into literal or cast nodes, while all other identifiers—along with `TokenKind::KeywordSuper`—emit `Expression::Identifier`.

In Pass 3 semantic binding ([Binder Type Checking](spec--compilation--pipeline--binder--type_checking)), `TypeCheckingVisitor::evaluate_expression_type_internal` inspects `Expression::Identifier` by slicing `&source_text[span.start..span.end]`, handling `"this"` and `"super"` receiver semantics first and otherwise querying [`SymbolTable::resolve_symbol`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/symbols.rs) across five deterministic lookup tiers. Once resolved, Pass 3 records the `SymbolId` in `resolved_symbols`, checks definite local initialization (`E0272`), enforces immutability on `const` and read-only targets (`E0210`, `E0253`), and lowers the binding in [`Emitter::emit_expression`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/emitter.rs) to either direct register reuse, `OpCode::PackClosure` for uncaptured function pointers, `OpCode::GetStatic` for module statics, or `OpCode::GetStaticGlobal` for external package statics.

> [!NOTE]
> Contextual receiver behavior for `this` and `super` is specified in full in [`this` Receiver Expression](spec--language--expressions--this) and [`super` Base Class Reference](spec--language--expressions--super), while namespace-qualified and static lookups (`Owner::member`) are specified in [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution).

> [!IMPORTANT]
> Local variables declared without an initializer are tracked by Pass 3 definite-assignment analysis; reading an uninitialized local identifier before it has been assigned along the active control-flow path fails compilation with `E0272` (`UninitializedVariableUsed`).

## Syntax and Lexical Grammar

Identifier expressions sit at the leaf (`parse_primary`) level of Solix's expression precedence hierarchy, enabling them to appear directly as operands or serve as the left-hand base of postfix `.`, `::`, `()`, `[]`, and `++`/`--` chains:

```ebnf
ident_expr      ::= identifier | "super" ;
identifier      ::= ( ASCII_ALPHA | "_" ) { ASCII_ALPHANUMERIC | "_" } ;
```

At the lexical layer, `LexerState::handle_identifier` requires the opening byte to satisfy `byte.is_ascii_alphabetic() || byte == b'_'`, followed by zero or more ASCII letters, digits, or `_`. Identifiers are strictly case-sensitive and cannot contain non-ASCII Unicode letters or punctuation; encountering a non-ASCII byte outside comments, strings, or character literals emits `TokenKind::Unknown` alongside `E0000` (`UnknownToken`) in [Lexer Errors](spec--compilation--diagnostics--lexer_errors). After scanning the full lexeme, `lookup_keyword` tests exact lowercase equality against the `58` entries of `KEYWORDS` (covering primitive types, declarations, `14` modifiers, control flow, and `new`, `super`, `instanceof`, `sizeof`), emitting `TokenKind::Identifier` whenever no keyword matches.

Inside `parse_primary`, `TokenKind::Identifier` triggers contextual disambiguation before producing an identifier node. Exact lexemes `"true"` and `"false"` yield `Expression::Literal` booleans, `"null"` yields `LiteralValue::Null`, and `"cast"` immediately followed by `(` parses an explicit `Expression::Cast`. Every remaining `TokenKind::Identifier`—including `"this"`—and `TokenKind::KeywordSuper` advances the `TokenCursor` and returns `Expression::Identifier { span }`. When an identifier is expected after `.` or `::` or in a declaration name (`consume_identifier`), supplying a non-identifier token such as a keyword or literal raises `E0102` (`ExpectedIdentifier`), whereas a missing primary expression raises `E0103` (`ExpectedExpression`) in [Parser Errors](spec--compilation--diagnostics--parser_errors).

## Contextual Rules, Modifiers, and Type Semantics

Identifier resolution in [`SymbolTable::resolve_symbol`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/binder/symbols.rs) follows a strict five-tier precedence order scoped to the active compilation unit (`source_id`):

First, the binder searches `scope_stack` from innermost lexical block to outermost function scope, resolving local variables and formal parameters while allowing inner blocks to shadow outer names cleanly. Second, it checks explicit non-wildcard `import` directives registered for `source_id`, matching either an explicit `as` alias or the imported leaf symbol name. Third, it searches declarations belonging to the active `package` prefix (`package_prefix::identifier`). Fourth, it probes wildcard imports (`import pkg.*;`) in order. Fifth, it falls back to a direct global fully qualified lookup. If none of the five tiers yields a `SymbolId` (and the lexeme is neither `"this"` nor `"super"`), Pass 3 records `E0201` (`UndefinedSymbol`) and evaluates the node to `Type::Error` so downstream checks do not cascade.

Definite assignment tracking protects local variables against uninitialized reads without penalizing plain initialization assignments. For each callable body, `TypeCheckingVisitor` tracks declared locals in `tracked_locals` and definitely assigned locals in `initialized_locals`. Before evaluating the target of a plain `=` assignment (`Expression::Assignment`), Pass 3 stores the target identifier span in `suppress_uninit_ident_check`, allowing `sample_count = 10;` to initialize `sample_count` without firing `E0272`. By contrast, compound assignments (`+=`, `-=`, `*=`, `/=`, `%=`), prefix/postfix `++`/`--`, and all value-reading positions leave `suppress_uninit_ident_check` unset, triggering `E0272` (`UninitializedVariableUsed`) whenever an uninitialized local is read.

Assignment and mutation validity depend on symbol mutability and symbol kind. Although `is_lvalue` in `parser.rs` accepts every `Expression::Identifier` syntactically, Pass 3 enforces semantic writability during assignment checking: writing to a `const` variable or constant field emits `E0210` (`CannotAssignToConst`), while writing to `"this"`, `"super"`, or any symbol classified by `is_read_only_symbol`—namely classes, methods, constructors, destructors, `FunctionPointer` declarations, enum names, or type aliases—emits `E0253` (`CannotAssignToReadOnly`). Note also that `const` local variables and `const` static fields satisfy `is_constant_expression`, making identifier references eligible inside `const` initializers and `switch` `case` labels when referencing constant declarations, whereas using any bare identifier as a standalone [Expression Statement](spec--language--statements--expression_statement) fails Pass 3 with `E0324` (`InvalidExpressionStatement`, prompting the user to add `()` when the identifier has `Type::FunctionPointer`).

## Ownership, Lowering, and Runtime Behavior

During bytecode generation, [`Emitter::emit_expression`](https://github.com/Jehudme/solix-language/blob/v3.12.0/crates/solix-compilation/src/phases/emitter/emitter.rs) lowers an `Expression::Identifier` across four distinct runtime paths depending on where the resolved symbol lives:

When `allocator.lookup_local(&name)` finds a local variable or parameter register (including `"this"` in register `r0`), no memory load instruction is emitted at all. If the caller supplied no fixed destination register (`target_reg == None`), the emitter simply returns `local_reg` directly for zero-copy register reuse; if a specific destination register `dst` is required and `dst != local_reg`, it emits a single `OpCode::Mov` (Format A) copying the tagged 64-bit `Value` slot within the active [`CallFrame`](spec--runtime--execution--call_frames).

When the identifier names a package-level or static function present in `function_ids` (used as a first-class callable value rather than the callee of an immediate `MethodCall`), the emitter emits `OpCode::PackClosure` with `func_id` and `0` captured registers, producing an allocation-free `Value::FnPtr` value. When the identifier resolves to a module-internal static variable in `static_layout`, it emits `OpCode::GetStatic` (Format B) indexed by static partition slot; when it resolves to an imported external static variable, `mangle_extern_static_symbol` produces a content-addressed `<pkg>#<sha256_16>::<Symbol>` constant-pool string via [External Symbol Mangler](spec--compilation--pipeline--emitter--external_mangler) and emits `OpCode::GetStaticGlobal`.

ARC reference-counting overhead for identifier expressions is governed by `Emitter::is_borrowed_reference` and [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion). Any local or static identifier whose type satisfies `is_reference_type()` is classified as a **borrowed reference** (except named functions converted into closures, which carry `Value::FnPtr` rather than heap objects). Consequently, passing a local variable as a call argument or reading it in an expression avoids emitting `IncRef` or `DecRef` around the temporary read; `IncRef` is emitted only when ownership is transferred into a newly assigned variable, object field, array element, or `return` value, while `DecRef` runs deterministically when the owning local's lexical scope exits.

## Verified Examples and Anti-Patterns

The valid example below demonstrates identifier resolution across all major tiers: explicit `import`, package-level `const` and `static` symbols, formal parameters, local variables initialized before use, block-level lexical shadowing, and referencing a static function identifier as a `FunctionPointer` value:

```solix
package app.identifier_demo;

import solix.io.Console;

public class Metrics {
    public static const int32 BASE_OFFSET = 100;

    public static int32 double_value(int32 input_value) {
        return input_value * 2;
    }
}

public class Main {
    public static int32 main() {
        int32 deferred_total;
        deferred_total = Metrics::BASE_OFFSET;

        int32 sample_count = 5;
        {
            int32 sample_count = 12;
            deferred_total += sample_count;
        }

        int32(*transform_fn)(int32) = Metrics::double_value;
        int32 final_score = deferred_total + transform_fn(sample_count);
        Console::println("ok");
        return final_score;
    }
}
```

The anti-pattern below illustrates identifier errors caught by the compiler: reading an uninitialized local (`E0272`), reassigning a `const` variable (`E0210`), referencing an undeclared symbol (`E0201`), and evaluating a bare function identifier as a statement (`E0324`):

```solix
// Anti-Pattern: uninitialized local reads, const reassignment, undefined symbols, and bare statements
package app.identifier_invalid;

public class Main {
    public static void trigger_helper() {
    }

    public static int32 main() {
        int32 missing_init;
        const int32 fixed_limit = 64;

        // int32 bad_read = missing_init + 1; // E0272: UninitializedVariableUsed
        // fixed_limit = 128;                 // E0210: CannotAssignToConst
        // int32 unknown_val = phantom_var;   // E0201: UndefinedSymbol
        // trigger_helper;                    // E0324: InvalidExpressionStatement (add '()')

        missing_init = fixed_limit;
        return missing_init;
    }
}
```

---

## References

### Uses / Redirects To
- [Expressions Index](spec--language--expressions--README) — Places identifier expressions inside the primary expression precedence tier.
- [Lexical Grammar](spec--language--lexical) — Defines ASCII identifier token scanning and the `58` reserved keywords excluded from identifier tokens.
- [Static Type System](spec--language--types) — Defines value-versus-reference typing applied to resolved identifiers.
- [`this` Receiver Expression](spec--language--expressions--this) — Documents special receiver resolution rules when an identifier lexeme is `this`.
- [`super` Base Class Reference](spec--language--expressions--super) — Documents superclass resolution rules when an identifier is `super`.
- [Binder Symbol Discovery](spec--compilation--pipeline--binder--symbol_discovery) — Documents how Pass 1 populates `SymbolTable` scopes, imports, and package symbols.
- [Binder Type Checking](spec--compilation--pipeline--binder--type_checking) — Documents Pass 3 lookup, `E0272` definite assignment, and mutability checks.
- [ARC Insertion](spec--compilation--pipeline--emitter--arc_insertion) — Explains borrowed reference tracking and lexical scope `DecRef` cleanup.

### Used By / Referenced From
- [Expressions Index](spec--language--expressions--README) — Indexes identifier expressions alongside all sibling primary and lookup forms.
- [Expression Statement](spec--language--statements--expression_statement) — Rejects bare identifier statements with `E0324` while validating call and assignment targets.
- [Instance Member Access (`.`)](spec--language--expressions--member_access) — Uses identifiers as base objects and member names in `object.member` lookups.
- [Static Scope Resolution (`::`)](spec--language--expressions--scope_resolution) — Uses identifiers as owner/namespace segments and member names in `Owner::member` lookups.
- [Assignment Expressions](spec--language--expressions--assignment) — Accepts mutable identifier expressions as assignable l-value targets.
