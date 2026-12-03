> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/control_flow/throw.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Throw Statement

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Raises an exception object onto the VM exception unwinder, walking exception handler tables (`try`/`catch`/`finally`) and dropping active ARC locals.

## 1. Syntax (EBNF)

```ebnf
throw_stmt ::= "throw" expression ";" ;
```

## 2. Example

```solix
throw new Exception("invalid state");
```

---

## References

### Uses / Redirects To
- [Control Flow Index](spec--language--statements--control_flow--README) — Sibling control-flow statements.
- [Try Statement](spec--language--statements--control_flow--try) — Structured exception handling.
- [Exception Tables Emitter](spec--compilation--pipeline--emitter--exception_tables) — Try-catch table emission.
- [Runtime Unwinding](spec--runtime--memory--unwinding) — Stack & ARC unwinding.

### Used By / Referenced From
- [Control Flow Index](spec--language--statements--control_flow--README) — Parent control-flow group.
- [Statements Index](spec--language--statements--README) — Top-level statement tree.
