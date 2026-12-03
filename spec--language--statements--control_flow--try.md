> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/try.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Try Statement

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Establishes a guarded region paired with one or more typed `catch` handlers and/or a deterministic `finally` cleanup block.

## 1. Syntax (EBNF)

```ebnf
try_stmt ::= "try" block { catch_clause } [ finally_clause ] ;
```

## 2. Example

```solix
try {
    risky_call();
} catch (Exception err) {
    handle(err);
} finally {
    cleanup();
}
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Catch Clause](spec--language--statements--control_flow--catch) — Typed exception interception.
- [Finally Clause](spec--language--statements--control_flow--finally) — Guaranteed cleanup handler.
- [Solixlib Exceptions](spec--solixlib--core--exceptions) — Standard exception hierarchy.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
