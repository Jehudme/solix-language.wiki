> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/finally.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Finally Clause

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Executes deterministically on normal `try` exit, `catch` completion, `return`, `break`, `continue`, or uncaught exception propagation.

## 1. Syntax (EBNF)

```ebnf
finally_clause ::= "finally" block ;
```

## 2. Example

```solix
finally {
    stream.close();
}
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Try Statement](spec--language--statements--control_flow--try) — Enclosing guarded block.
- [Runtime Unwinding](spec--runtime--memory--unwinding) — Guaranteed finally invocation.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
