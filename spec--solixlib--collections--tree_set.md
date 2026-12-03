> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/collections/tree_set.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.collections` — Tree Set

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/TreeSet.slx`](../../../../../libraries/solixlib/src/collections/TreeSet.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
Ordered balanced tree set `TreeSet`.

> [!NOTE]
> **Package:** `package solix.collections;` | **Declarations:** class `TreeSetIterator<T>`, class `TreeSet<T>`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `bool has_next()`
- `T next()`
- `int32 size()`
- `bool is_empty()`
- `void clear()`
- `bool contains(T item)`
- `bool add(T item)`
- `bool remove(T item)`
- `T first()`
- `T last()`
- `TreeSet<T> subset(T from_element, T to_element)`
- `T[] to_array()`
- `List<T> to_list()`
- `IIterator<T> iterator()`
- `void for_each(void(*)`
- `void union_with(TreeSet<T> other_set)`
- `void union_with(ISet<T> other_set)`
- `void intersect_with(TreeSet<T> other_set)`
- `void intersect_with(ISet<T> other_set)`
- `void difference_with(TreeSet<T> other_set)`
- `void difference_with(ISet<T> other_set)`
- `bool is_subset_of(TreeSet<T> other_set)`
- `bool is_subset_of(ISet<T> other_set)`
- `bool is_superset_of(TreeSet<T> other_set)`
- `bool is_superset_of(ISet<T> other_set)`
- `String to_string()`

---

## References

### Uses / Redirects To
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
