> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/operator.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Operator Overload Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines custom class semantics for arithmetic (`+`, `-`, `*`, `/`, `%`), comparison (`==`, `!=`, `<`, `<=`, `>`, `>=`), bitwise/unary (`&`, `~`, `!`, `++`, `--`), and indexing (`[]`) operators.

> [!NOTE]
> Permitted Context: **Inside `class` body (`public`, `inline`)**

## 1. Syntax (EBNF)

```ebnf
op_decl ::= [modifiers] [type_annotation] "operator" op_symbol "(" [param_list] ")" ["=>" type_annotation] block ;
```

## 2. Example

```solix
public Vector2 operator +(Vector2 right_vec) {
    return new Vector2(this.coord_x + right_vec.coord_x, this.coord_y + right_vec.coord_y);
}
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Binary Expression](spec--language--expressions--binary) — Dispatches binary ops to overloads.
- [Unary Expression](spec--language--expressions--unary) — Dispatches unary/inc/dec ops.
- [Binder Call Normalization](spec--compilation--pipeline--binder--call_normalization) — Lowers operator usage to method calls.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
