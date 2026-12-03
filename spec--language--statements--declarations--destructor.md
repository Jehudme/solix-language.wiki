> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/destructor.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Destructor Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Deterministic RAII cleanup hook invoked automatically when an object's strong ARC reference count reaches zero. Must accept zero parameters, take zero modifiers, match its enclosing class name (`DestructorNameMismatch`), and appear at most once per class (`MultipleDestructorsInClass`); throwing inside a destructor triggers `E0320`.

> [!NOTE]
> Permitted Context: **Inside `class` body (`~ClassName() { ... }`, zero modifiers allowed)**

## 1. Syntax (EBNF)

```ebnf
dtor_decl ::= "~" ClassIdent "(" ")" block ;
```

## 2. Example

```solix
~FileHandle() {
    this.close_internal();
}
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [ARC Memory Model](spec--runtime--memory--arc) — Zero-refcount destructor invocation.
- [Exception Unwinding](spec--runtime--memory--unwinding) — RAII destructor drops on `throw` unwind.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — `E0320` destructor diagnostic.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
