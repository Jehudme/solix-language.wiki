> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/switch.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Switch Statement

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Multi-way constant branch over `case <const>:` labels and optional `default:` fallback (`E0322` when non-constant case values appear).

## 1. Syntax (EBNF)

```ebnf
switch_stmt ::= "switch" "(" expr ")" "{" { "case" const_expr ":" { stmt } } [ "default" ":" { stmt } ] "}" ;
```

## 2. Example

```solix
switch (mode) {
    case 1: return 10;
    default: return 0;
}
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Enum Declaration](spec--language--statements--declarations--enum) — Enum constants in `case` branches.
- [Break Statement](spec--language--statements--control_flow--break) — Terminating switch fallthrough.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — `E0322` switch diagnostics.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
