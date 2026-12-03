> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/primitives/uint64.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Type: `uint64`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/types.rs`](../../../../../crates/solix-common/src/types.rs), [`crates/solix-runtime/src/value/model.rs`](../../../../../crates/solix-runtime/src/value/model.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative specification of the Solix `uint64` built-in type (Unsigned 64-bit integer).

> [!NOTE]
> Memory width: **8 bytes** | VM Representation: **Immediate `Value::U64`**

## 1. Grammar & Type Contract

```ebnf
type_spec ::= "uint64" | ... ;
```

* **Domain / Form:** `0 ..= 2^64 - 1`
* **Semantics:** Unsigned 64-bit integer supporting opaque native handles and bitmasks.

## 2. Example

```solix
package app.prim_uint64;

public class Main {
    public static int32 main() {
        `uint64 flags_bits = 1;`
        return 0;
    }
}
```

```solix
// Anti-Pattern -> type mismatch or invalid conversion (E0201 / E0210)
// uint64 invalid_init = null; // invalid for non-nullable value primitives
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
