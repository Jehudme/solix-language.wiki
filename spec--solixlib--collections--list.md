> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/collections/list.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.collections` — List

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/List.slx`](../../../../../libraries/solixlib/src/collections/List.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Growable array-backed `List` & iterator.

> [!NOTE]
> **Package:** `package solix.collections;` | **Declarations:** class `ListIterator<T>`, class `List<T>`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `bool has_next()`
- `T next()`
- `int32 size()`
- `int32 capacity()`
- `bool is_empty()`
- `void clear()`
- `T[] to_array()`
- `void ensure_capacity(int32 minimum_capacity)`
- `void shrink_to_fit()`
- `T get(int32 index)`
- `T set(int32 index, T item)`
- `void add(T item)`
- `void insert(int32 index, T item)`
- `T remove_at(int32 index)`
- `bool remove(T item)`
- `int32 index_of(T item)`
- `bool contains(T item)`
- `List<T> sub_list(int32 start_index, int32 count_to_take)`
- `void reverse()`
- `void for_each(void(*)`
- `List<T> filter(bool(*)`
- `T reduce(T initial_value, T(*)`
- `T reduce(T(*)`
- `bool any(bool(*)`
- `bool all(bool(*)`
- `int32 count_if(bool(*)`
- `Optional<T> find(bool(*)`
- `void sort(int32(*)`

---

## References

### Uses / Redirects To
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
