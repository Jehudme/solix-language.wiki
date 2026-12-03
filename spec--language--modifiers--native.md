> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/modifiers/native.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Modifier: `native`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/parser.rs`](../../../../../crates/solix-compilation/src/phases/parser/parser.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative contract for the `native` modifier (FFI Bridge).

> [!NOTE]
> Category: **FFI Bridge** | Permitted on: **Free functions, class methods (bodyless `;`)**

## 1. Syntax & Compatibility

```ebnf
modifier_list ::= "native" { modifier_kw } ;
```

* **Semantics:** Binds a Solix declaration to a host Rust/C runtime intrinsic or loaded dynamic library symbol (`NativeRegistry`).
* **Constraints:** Duplicate `native` on one declaration fails parsing (`DuplicateModifierOnDeclaration`); combining multiple access modifiers (`public private`) triggers `ConflictingVisibilityModifiers`.

## 2. Examples

```solix
`private static native void native_flush();`
```

```solix
// Anti-Pattern -> invalid on destructor (~ClassName) or duplicated
// native native int32 duplicate_mod = 1;
```

---

## References

### Uses / Redirects To
- [Modifiers Index](spec--language--modifiers--README) — Parent modifiers overview.
- [Binder Errors](spec--compilation--diagnostics--binder_errors) — Semantic modifier diagnostics.
- [FFI Index](spec--runtime--ffi--README) — Native C & Rust binding contract.

### Used By / Referenced From
- [Modifiers Index](spec--language--modifiers--README) — Modifiers table.
- [Declarations Index](spec--language--statements--declarations--README) — Declarations using modifiers.
- [Solixlib Native Companion](spec--solixlib--packaging--native_companion) — Standard library native bindings.
