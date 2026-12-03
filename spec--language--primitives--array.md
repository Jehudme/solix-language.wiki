> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/primitives/array.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Type: `array`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/types.rs`](../../../../../crates/solix-common/src/types.rs), [`crates/solix-runtime/src/value/model.rs`](../../../../../crates/solix-runtime/src/value/model.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative specification of the Solix `array` built-in type (Homogeneous heap-allocated array (`Type[]`)).

> [!NOTE]
> Memory width: **ARC reference** | VM Representation: **ARC `Value::Array` (`BlockTag::ArrayRef`)**

## 1. Grammar & Type Contract

```ebnf
type_spec ::= "array" | ... ;
```

* **Domain / Form:** `[e1, e2]` or `new Type[len]`
* **Semantics:** Bounds-checked dynamic homogeneous array of arbitrary nesting depth (`int32[][]`); out-of-bounds traps with `R0004`.

## 2. Example

```solix
package app.prim_array;

public class Main {
    public static int32 main() {
        `int32[] scores = [10, 20, 30];`
        return 0;
    }
}
```

```solix
// Anti-Pattern -> type mismatch or invalid conversion (E0201 / E0210)
// array invalid_init = null; // invalid for non-nullable value primitives
```

---

## References

### Uses / Redirects To
- [Primitives Index](spec--language--primitives--README) — Sibling primitives table.
- [Static Type System](spec--language--types) — Type compatibility & coercion rules.
- [Runtime Value Model](spec--runtime--execution--value_model) — 64-bit VM tagged representation.
- [Array Creation Expression](spec--language--expressions--array_creation) — `new Type[len]` allocation.
- [Array Access Expression](spec--language--expressions--array_access) — Bounds-checked indexing.

### Used By / Referenced From
- [Primitives Index](spec--language--primitives--README) — Parent primitives group.
- [Static Type System](spec--language--types) — Type grammar.
- [Literal Expression](spec--language--expressions--literal) — Literal type inference.
