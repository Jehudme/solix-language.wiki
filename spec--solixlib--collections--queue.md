> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/collections/queue.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.collections` — Queue

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/Queue.slx`](../../../../../libraries/solixlib/src/collections/Queue.slx) |
| **Last Verified** | `2026-12-03` |

## Summary
FIFO `Queue` collection.

> [!NOTE]
> **Package:** `package solix.collections;` | **Declarations:** class `Queue<T>`
> **Implementation Boundary:** Pure Solix implementation.

## Exported Public Signatures (Excerpt)
- `int32 size()`
- `bool is_empty()`
- `void clear()`
- `void enqueue(T item)`
- `void add(T item)`
- `T dequeue()`
- `T peek()`
- `bool contains(T item)`
- `bool remove(T item)`
- `T[] to_array()`
- `IIterator<T> iterator()`
- `String to_string()`

---

## References

### Uses / Redirects To
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
- [Native Companion](spec--solixlib--packaging--native_companion) — `__native_solixlib` FFI boundary.

### Used By / Referenced From
- [Collections Index](spec--solixlib--collections--README) — Parent module category.
