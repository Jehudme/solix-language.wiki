> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Language Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/tokens.rs`](../../../../crates/solix-common/src/tokens.rs), [`crates/solix-compilation/src/phases/parser/`](../../../../crates/solix-compilation/src/phases/parser/) |
| **Last Verified** | `2026-12-03` |

## Summary
Master index of all normative Solix language specifications covering lexical tokens, static types, primitive scalar/composite types, modifiers, statements, and expressions.

> [!IMPORTANT]
> Every leaf specification in `docs/spec/language/` documents one syntactic construct or type category and includes EBNF syntax, modifier compatibility, evaluation semantics, and valid/invalid examples.

## Language Categories

| Category | Scope | Entrypoint |
| :--- | :--- | :--- |
| **Lexical Grammar** | Identifiers, numeric/char/string literals, comments, keywords & operators | [lexical.md](spec--language--lexical) |
| **Type System** | Nominal classes/interfaces/enums, generics, arrays, tuples & coercion rules | [types.md](spec--language--types) |
| **Primitives** | 16 built-in primitive types (`int8`..`uint64`, `float32/64`, `bool`, `char`, `string`, `tuple`, `void`, `array`) | [primitives/README.md](spec--language--primitives--README) |
| **Modifiers** | 14 visibility, storage, dispatch, inline & FFI qualifiers | [modifiers/README.md](spec--language--modifiers--README) |
| **Statements** | Expression statements, 14 declarations & 16 control-flow statements | [statements/README.md](spec--language--statements--README) |
| **Expressions** | Precedence, primary expressions, operators, calls, casts & lambdas | [expressions/README.md](spec--language--expressions--README) |

---

## References

### Uses / Redirects To
- [Lexical Grammar](spec--language--lexical) — Character encoding, tokens, literals, comments & operators.
- [Type System](spec--language--types) — Static typing, generic instantiation, subtyping & casts.
- [Primitives Index](spec--language--primitives--README) — All 16 built-in primitive types.
- [Modifiers Index](spec--language--modifiers--README) — All 14 declaration & member modifiers.
- [Statements Index](spec--language--statements--README) — Expression, declaration & control-flow statements.
- [Expressions Index](spec--language--expressions--README) — All 21 value-producing expression forms.

### Used By / Referenced From
- [Language Architecture](architecture--language) — Parent domain architecture.
- [Specifications Hub](spec--README) — Top-level specifications directory.
- [Lexical Grammar](spec--language--lexical) — Member specification.
- [Type System](spec--language--types) — Member specification.
- [Primitives Index](spec--language--primitives--README) — Member category.
- [Modifiers Index](spec--language--modifiers--README) — Member category.
- [Statements Index](spec--language--statements--README) — Member category.
- [Expressions Index](spec--language--expressions--README) — Member category.
