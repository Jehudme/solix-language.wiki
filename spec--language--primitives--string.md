> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/primitives/string.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Type: `string`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/types.rs`](../../../../../crates/solix-common/src/types.rs), [`crates/solix-runtime/src/value/model.rs`](../../../../../crates/solix-runtime/src/value/model.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative specification of the Solix `string` built-in type (Immutable UTF-8 ARC heap string).

> [!NOTE]
> Memory width: **Heap reference (ARC)** | VM Representation: **ARC `Value::String` (`BlockTag::String`)**

## 1. Grammar & Type Contract

```ebnf
type_spec ::= "string" | ... ;
```

* **Domain / Form:** Quoted literal `"..."`
* **Semantics:** Built-in immutable string type supporting `+` concatenation, indexing `[index]`, `.length()`, and `solix::core::String` methods.

## 2. Example

```solix
package app.prim_string;

public class Main {
    public static int32 main() {
        `string label = "solix";`
        return 0;
    }
}
```

```solix
// Anti-Pattern -> type mismatch or invalid conversion (E0201 / E0210)
// string invalid_init = null; // invalid for non-nullable value primitives
```

---

## References

### Uses / Redirects To
- [Primitives Index](spec--language--primitives--README) — Sibling primitives table.
- [Static Type System](spec--language--types) — Type compatibility & coercion rules.
- [Runtime Value Model](spec--runtime--execution--value_model) — 64-bit VM tagged representation.
- [Solixlib String](spec--solixlib--core--string) — Standard library methods on `string`.

### Used By / Referenced From
- [Primitives Index](spec--language--primitives--README) — Parent primitives group.
- [Static Type System](spec--language--types) — Type grammar.
- [Literal Expression](spec--language--expressions--literal) — Literal type inference.
