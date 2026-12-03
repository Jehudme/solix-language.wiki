> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/constructor.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Constructor Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Initializes newly allocated `VirtualHeap` instances (`new Class(args)`), optionally chaining to parent constructor with `: super(args)` before executing body statements.

> [!NOTE]
> Permitted Context: **Inside `class` body (`public`, `protected`, `private`, `internal`, `inline`, `extern`)**

## 1. Syntax (EBNF)

```ebnf
ctor_decl ::= [modifiers] ClassIdent "(" [param_list] ")" [ ":" "super" "(" [arg_list] ")" ] block ;
```

## 2. Example

```solix
public Player(string player_name) : super(player_name) {
    this.score = 0;
}
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Instantiation Expression](spec--language--expressions--instantiation) — `new` heap allocation + constructor invocation.
- [Super Expression](spec--language--expressions--super) — Superclass constructor chaining.
- [Class Declaration](spec--language--statements--declarations--class) — Enclosing class.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
