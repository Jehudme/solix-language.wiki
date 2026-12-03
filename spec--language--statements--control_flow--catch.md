> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/catch.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Catch Clause

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Intercepts thrown exceptions matching the parameter class type (or base `Exception`), binding the instance inside the catch scope.

## 1. Syntax (EBNF)

```ebnf
catch_clause ::= "catch" "(" type_annotation ident ")" block ;
```

## 2. Example

```solix
catch (IOException io_err) {
    Console::println(io_err.message);
}
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Try Statement](spec--language--statements--control_flow--try) — Enclosing guarded block.
- [Throw Statement](spec--language--statements--control_flow--throw) — Exception origin.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
