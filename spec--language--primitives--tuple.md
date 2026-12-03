> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/primitives/tuple.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Type: `tuple`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/types.rs`](../../../../../crates/solix-common/src/types.rs), [`crates/solix-runtime/src/value/model.rs`](../../../../../crates/solix-runtime/src/value/model.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative specification of the Solix `tuple` built-in type (First-class heterogeneous tuple).

> [!NOTE]
> Memory width: **8-byte ARC handle** | VM Representation: **ARC `Value::Tuple` (`BlockTag::Tuple`)**

## 1. Grammar & Type Contract

```ebnf
type_spec ::= "tuple" | ... ;
```

* **Domain / Form:** `(a, b)` or `tuple(a, b)`
* **Semantics:** Fixed-arity ordered heterogeneous tuple typed as `tuple<T1, T2>` or `(T1, T2)`.

## 2. Example

```solix
package app.prim_tuple;

public class Main {
    public static int32 main() {
        `(int32, bool) pair = (10, true);`
        return 0;
    }
}
```

```solix
// Anti-Pattern -> type mismatch or invalid conversion (E0201 / E0210)
// tuple invalid_init = null; // invalid for non-nullable value primitives
```

---

## References

### Uses / Redirects To
- [Primitives Index](spec--language--primitives--README) — Sibling primitives table.
- [Static Type System](spec--language--types) — Type compatibility & coercion rules.
- [Runtime Value Model](spec--runtime--execution--value_model) — 64-bit VM tagged representation.

### Used By / Referenced From
- [Primitives Index](spec--language--primitives--README) — Parent primitives group.
- [Static Type System](spec--language--types) — Type grammar.
- [Literal Expression](spec--language--expressions--literal) — Literal type inference.
