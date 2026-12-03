> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/assertion.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Assert Statement

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Evaluates a `bool` predicate at runtime (`assert(cond)` or `assert(cond, message)`); traps with `RuntimeErrorCode::AssertionFailed` (`R0007`) if `false`.

## 1. Syntax (EBNF)

```ebnf
assert_stmt ::= "assert" "(" bool_expr [ "," string_expr ] ")" ";" ;
```

## 2. Example

```solix
assert(balance >= 0, "balance must stay non-negative");
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Runtime Traps](spec--runtime--errors--runtime_traps) — `R0007` assertion failure trap.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
