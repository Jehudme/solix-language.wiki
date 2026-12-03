> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/field.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Field Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Declares typed instance state stored in `VirtualHeap` object slots or per-program global state (`static`) stored in `VirtualHeap` static partition slots (`GetStatic`/`SetStatic`).

> [!NOTE]
> Permitted Context: **Inside `class` body (`public`, `protected`, `private`, `internal`, `static`, `const`, `weak`, `extern`)**

## 1. Syntax (EBNF)

```ebnf
field_decl ::= [modifiers] type_annotation ident [ "=" expression ] ";" ;
```

## 2. Example

```solix
private int32 health = 100;
public static int32 instance_count = 0;
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Class Declaration](spec--language--statements--declarations--class) — Enclosing object type.
- [Weak Modifier](spec--language--modifiers--weak) — Non-owning `weak` reference fields.
- [Static Layout Emitter](spec--compilation--pipeline--emitter--static_layout) — Global `static` slot indices & `@init`.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
