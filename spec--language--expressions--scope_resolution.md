> **Documentation Snapshot:** Published for **Solix v3.10.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.0/docs/spec/language/expressions/scope_resolution.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Static Scope Resolution (`::`)

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/expressions.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs), [`crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The static scope resolution operator (`::`) resolves compile-time namespace paths, package-qualified top-level declarations, class `static` fields and methods, and `enum` variants via `Owner::member`. Represented as [`Expression::MemberAccess`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-compilation/src/phases/parser/statements/expressions.rs) with `is_scope_resolution: true`, `::` keeps compile-time type and namespace navigation syntactically disjoint from runtime object dereferencing ([Instance Member Access (`.`)](spec--language--expressions--member_access)), preventing variable shadowing from silently hijacking static calls or type lookups.

When the parser encounters `::` in postfix position or inside a `TypeAnnotation` qualified path (`solix::collections::List`), it builds a chain of `MemberAccess` segments linking parent namespaces or enclosing types cleanly to their terminal member identifier. In `pass3_type_checking.rs`, [`get_qualified_member_path`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs) first attempts to resolve multi-segment `::` chains as full package-qualified symbols or imported module aliases (`import solix.io.Console;`), before falling back to single-step class static member or enum variant resolution.

Attempting to access an instance field, instance method, or `.length` property with `::` triggers `E0227` (`InstanceAccessViaScopeResolution`) or `E0263` (`InstanceMethodAccessViaStatic`). Similarly, writing `.` inside a type annotation instead of `::` triggers `E0157` (`DotNotAllowedInTypePath`), reinforcing one uniform scoping notation across imports, types, enums, and static call sites.

> [!NOTE]
> Imported packages marked `private` in `manifest.yaml` remain invisible outside the owning package, and external library symbols lower through content-addressed `<pkg>#<sha256_16>::symbol` mangling during emission; see [External Symbol Mangling](spec--compilation--pipeline--emitter--external_mangler) and [Visibility Rules](spec--compilation--project_config--visibility_rules) for cross-package guarantees.

---

## Syntax and Lexical Grammar

In expressions, `::` parses at the same postfix precedence tier as `.`, allowing arbitrary package qualifiers (`solix::math::Math::sqrt`) and generic static method calls (`Factory::create<User>()`) to chain naturally left-to-right.

```ebnf
scope_resolution ::= postfix_expr "::" identifier ;
qualified_type   ::= identifier { "::" identifier } [ "<" type_list ">" ] ;
```

Unlike `.`, `::` also serves as the sole legal separator in qualified type annotations (`qualified_type`). Both [`TokenKind::ScopeResolution`](https://github.com/Jehudme/solix-language/blob/v3.10.0/crates/solix-common/src/tokens.rs) (`::`) and AST `is_scope_resolution: true` flags flow directly into semantic binding so parser diagnostics and IDE semantic tokens classify namespaces, types, and static members uniformly.

---

## Contextual Rules, Modifiers, and Type Semantics

Semantic binding evaluates `Owner::member` in three distinct resolution modes. First, if the chain matches a declared `package` path or imported namespace (`pkg::sub::helper`), `pass3_type_checking.rs` looks up top-level functions, `const` values, and package globals directly in `SymbolTable` while honoring `public` vs `internal` visibility boundaries. Second, if the left-hand target resolves to a `Type::Class` (or type alias resolving to a class via `unwrap_alias()`), the binder looks up `static` fields, `const` fields, and `static` methods on that class, rejecting instance-only members with `E0227` or `E0263`.

Third, if the left-hand target resolves to an `enum` declaration (`Color::Red`), `::` selects the corresponding variant and assigns the enum's canonical `Type::Enum` type, making `EnumType::Variant` usable inside constant initializers, `switch` labels, and `static` expressions. Whenever a dependency edge uses an explicit alias (`import pkg.Helper as AliasHelper;`), `AliasHelper::run()` resolves identically to the underlying package symbol while checking `VisiblePackageEntry` permissions (`E0232` on undeclared packages).

---

## Ownership, Lowering, and Runtime Behavior

Because `::` always names a statically known package symbol, class static slot, or compile-time enum discriminant, lowering emits zero receiver-pointer checks or vtable lookups. Enum variant accesses fold immediately to typed integer constants (`LoadI32` / `LoadI64`), static fields lower to `GetStatic` / `SetStatic` (or `GetStaticDirect` / `SetStaticDirect` after VM relocation), and static methods lower to `CallDirect` for intra-module targets or content-addressed `CallExtern` instructions for external package targets ([Static Layout](spec--compilation--pipeline--emitter--static_layout)).

When referencing static fields holding ARC-managed objects, loading via `Class::cached_item` retains the reference safely on read and releases the previous static slot value cleanly on reassignment ([ARC Memory](spec--runtime--memory--arc)). Runtime initialization of static globals runs in strict topological dependency order (`@init` post-order) prior to `Main::main` so cross-package `::` reads observe fully initialized constants ([Static Initialization](spec--runtime--loader--static_initialization)).

---

## Verified Examples and Anti-Patterns

The valid example below resolves enum variants, static class constants, and static methods through `::`, while combining cleanly with `.` on runtime instances.

```solix
package app.scope_demo;

import solix.io.Console;

public enum LogLevel {
    Info,
    Warn,
    Error
}

public class Formatter {
    public static string prefix = "[SOLIX] ";

    public static string tag(LogLevel level_value) {
        if (level_value == LogLevel::Error) {
            return Formatter::prefix + "ERROR";
        }
        return Formatter::prefix + "INFO";
    }
}

public class Main {
    public static int32 main() {
        Console::println(Formatter::tag(LogLevel::Info));
        return 0;
    }
}
```

Using `::` to access an instance field or calling `::length` on an array or string fails semantic validation with `E0227`:

```solix
package app.scope_anti_pattern;

public class Main {
    public static int32 main() {
        int32[] values = [1, 2, 3];
        // Anti-Pattern: `.length` is an instance property; using `::` emits E0227
        return values::length;
    }
}
```

---

## References

### Uses / Redirects To
- [Expressions Index](spec--language--expressions--README) — Surveys expression forms and postfix operator precedence.
- [Instance Member Access (`.`)](spec--language--expressions--member_access) — Specifies the companion `.` operator for runtime instance fields, methods, and `.length`.
- [Static Modifier](spec--language--modifiers--static) — Defines `static` fields and methods accessed through `::`.
- [Enum Declaration](spec--language--statements--declarations--enum) — Specifies enumerated types and variant resolution via `Enum::Variant`.
- [External Symbol Mangling](spec--compilation--pipeline--emitter--external_mangler) — Details `<pkg>#<sha256_16>::symbol` hashing for cross-package `::` calls.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Catalogs `E0227`, `E0263`, and `E0157` scope-operator diagnostics.

### Used By / Referenced From
- [Expressions Index](spec--language--expressions--README) — Indexes scope resolution among primary/postfix lookup expressions.
- [Static Type System](spec--language--types) — Uses `::` as the canonical separator in qualified type annotations.
- [Language Architecture](architecture--language) — Establishes the `.` vs `::` separation invariant.
