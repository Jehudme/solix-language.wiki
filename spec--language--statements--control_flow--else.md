> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/else.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Else Branch Clause

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Optional fallback clause paired with `if`; executes strictly when the preceding `if` predicate evaluates `false`.

## 1. Syntax (EBNF)

```ebnf
else_clause ::= "else" ( block | if_stmt | statement ) ;
```

## 2. Example

```solix
if (ready) {
    start();
} else {
    wait_turn();
}
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [If Statement](spec--language--statements--control_flow--if) — Required preceding conditional.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
