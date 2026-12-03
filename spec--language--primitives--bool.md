> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/primitives/bool.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Type: `bool`

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-common/src/types.rs`](../../../../../crates/solix-common/src/types.rs), [`crates/solix-runtime/src/value/model.rs`](../../../../../crates/solix-runtime/src/value/model.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Normative specification of the Solix `bool` built-in type (Boolean truth value).

> [!NOTE]
> Memory width: **1 byte** | VM Representation: **Immediate `Value::Bool`**

## 1. Grammar & Type Contract

```ebnf
type_spec ::= "bool" | ... ;
```

* **Domain / Form:** `true` or `false`
* **Semantics:** Strictly typed truth value for `if`, `while`, `for`, `do..while`, `assert`, `!`, `&&`, and `||` (integers do not implicitly coerce to `bool`).

## 2. Example

```solix
package app.prim_bool;

public class Main {
    public static int32 main() {
        `bool is_ready = true;`
        return 0;
    }
}
```

```solix
// Anti-Pattern -> type mismatch or invalid conversion (E0201 / E0210)
// bool invalid_init = null; // invalid for non-nullable value primitives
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
