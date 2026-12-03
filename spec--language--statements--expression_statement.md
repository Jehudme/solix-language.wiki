> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/expression_statement.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Expression Statement

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/mod.rs`](../../../../../crates/solix-compilation/src/phases/parser/statements/mod.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Executes any expression followed by a semicolon (`;`), discarding its result while preserving side effects.

> [!WARNING]
> Top-level bare expression statements outside functions/methods are forbidden; side-effect-free standalone expressions inside blocks are rejected with `E0324`.

## 1. Grammar & Semantics

```ebnf
expression_stmt ::= expression ";" ;
```

* Evaluated inside method, constructor, destructor, operator, or lambda blocks. Common forms are assignments (`total += 1;`), calls (`Console::println("ok");`), and prefix/postfix updates (`index++;`).

## 2. Example

```solix
int32 total_items = 0;
total_items += 1;
```

---

## References

### Uses / Redirects To
- [Call Expression](spec--language--expressions--call) — Method/function invocation statements.
- [Assignment Expression](spec--language--expressions--assignment) — Variable/field assignment statements.
- [Unary Expression](spec--language--expressions--unary) — Increment/decrement side effects.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — `E0324` useless expression statement.

### Used By / Referenced From
- [Statements Index](spec--language--statements--README) — Parent group.
- [Block Statement](spec--language--statements--control_flow--block) — Statement container.
- [Binder Type Checking](spec--compilation--pipeline--binder--type_checking) — Type & side-effect validation.
