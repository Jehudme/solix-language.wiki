> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/exit.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Exit Statement

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Halts VM execution immediately (`exit(code);`), terminating call frames and propagating the integer exit code to the host or OS.

## 1. Syntax (EBNF)

```ebnf
exit_stmt ::= "exit" "(" int32_expr ")" ";" ;
```

## 2. Example

```solix
exit(0);
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Runtime VM ISA](spec--runtime--execution--isa) — `OpCode::Exit` instruction semantics.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
