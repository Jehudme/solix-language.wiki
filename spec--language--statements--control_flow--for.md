> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/for.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# For Loop Statement

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Counter/condition loop `(init; cond; update) body`; unit-stride integer loops enable fast `ForLoopI32` superinstruction optimization.

## 1. Syntax (EBNF)

```ebnf
for_stmt ::= "for" "(" [ init_stmt ] ";" [ bool_expr ] ";" [ update_expr ] ")" statement ;
```

## 2. Example

```solix
for (int32 idx = 0; idx < 10; idx++) {
    sum += idx;
}
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Break Statement](spec--language--statements--control_flow--break) — Early loop termination.
- [Continue Statement](spec--language--statements--control_flow--continue) — Skip to loop step/update.
- [Control Flow Emitter](spec--compilation--pipeline--emitter--control_flow) — `ForLoopI32` lowering.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
