> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/variable.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Local Variable Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Declares a lexically scoped local register binding. Marked `const` prevents re-assignment; reference locals trigger deterministic ARC `DecRef` at block exit.

> [!NOTE]
> Permitted Context: **Inside any statement block (`[const] Type name [= expr];`)**

## 1. Syntax (EBNF)

```ebnf
var_decl ::= [ "const" ] type_annotation ident [ "=" expression ] ";" ;
```

## 2. Example

```solix
int32 score = 10;
const float64 gravity = 9.81;
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Const Modifier](spec--language--modifiers--const) — Read-only local bindings.
- [Block Statement](spec--language--statements--control_flow--block) — Lexical scope & ARC cleanup boundary.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
