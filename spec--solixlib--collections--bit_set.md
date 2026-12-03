> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/collections/bit_set.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.collections` — Bit Set

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/BitSet.slx`](../../../../../libraries/solixlib/src/collections/BitSet.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Compact bit-vector `BitSet`.

> [!NOTE]
> **Package:** `package solix.collections;` | **Declarations:** class `BitSet`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `int32 size()`
- `int32 length()`
- `bool is_empty()`
- `int32 cardinality()`
- `bool get(int32 bit_index)`
- `void set(int32 bit_index)`
- `void set_value(int32 bit_index, bool bit_value)`
- `void clear(int32 bit_index)`
- `void clear_all()`
- `void flip(int32 bit_index)`
- `void and_with(BitSet other_bitset)`
- `void and(BitSet other_bitset)`
- `void or_with(BitSet other_bitset)`
- `void or(BitSet other_bitset)`
- `void xor_with(BitSet other_bitset)`
- `void xor(BitSet other_bitset)`
- `void and_not(BitSet other_bitset)`
- `int32 next_set_bit(int32 from_index)`
- `int32 next_clear_bit(int32 from_index)`
- `String to_string()`

---

## References

### Uses / Redirects To
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
