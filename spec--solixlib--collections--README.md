> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/solixlib/collections/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Generic Collections Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/`](../../../../../libraries/solixlib/src/collections/) |
| **Last Verified** | `2026-12-03` |

## Summary
Generic lists, queues, stacks, deques, heaps, circular buffers, hash/tree maps & sets, bitsets, and algorithms (`solix.collections`).

## Module Types

| Spec | Description |
| :--- | :--- |
| [interfaces](spec--solixlib--collections--interfaces) | `IIterator`, `IIterable`, `IReadOnlyCollection`, `ICollection`, `IList`, `IDeque`, `ISet`, `IMap`. |
| [algorithms](spec--solixlib--collections--algorithms) | Sorting, binary search & sequence algorithms. |
| [collections_util](spec--solixlib--collections--collections_util) | Static helper utilities in `Collections`. |
| [key_value_pair](spec--solixlib--collections--key_value_pair) | Ordered key-value pair tuple class. |
| [list](spec--solixlib--collections--list) | Growable array-backed `List` & iterator. |
| [linked_list](spec--solixlib--collections--linked_list) | Doubly linked list with `weak` parent/prev links (`LinkedList`). |
| [stack](spec--solixlib--collections--stack) | LIFO `Stack` collection & iterator. |
| [queue](spec--solixlib--collections--queue) | FIFO `Queue` collection. |
| [deque](spec--solixlib--collections--deque) | Double-ended `Deque` collection. |
| [priority_queue](spec--solixlib--collections--priority_queue) | Binary-heap `PriorityQueue`. |
| [circular_buffer](spec--solixlib--collections--circular_buffer) | Fixed-capacity ring buffer `CircularBuffer`. |
| [hash_map](spec--solixlib--collections--hash_map) | Open-addressed hash map `HashMap`. |
| [tree_map](spec--solixlib--collections--tree_map) | Balanced ordered tree map with `weak` parent references (`TreeMap`). |
| [hash_set](spec--solixlib--collections--hash_set) | Hash-backed unique set `HashSet`. |
| [tree_set](spec--solixlib--collections--tree_set) | Ordered balanced tree set `TreeSet`. |
| [bit_set](spec--solixlib--collections--bit_set) | Compact bit-vector `BitSet`. |

---

## References

### Uses / Redirects To
- [interfaces](spec--solixlib--collections--interfaces) — `IIterator`, `IIterable`, `IReadOnlyCollection`, `ICollection`, `IList`, `IDeque`, `I
- [algorithms](spec--solixlib--collections--algorithms) — Sorting, binary search & sequence algorithms.
- [collections_util](spec--solixlib--collections--collections_util) — Static helper utilities in `Collections`.
- [key_value_pair](spec--solixlib--collections--key_value_pair) — Ordered key-value pair tuple class.
- [list](spec--solixlib--collections--list) — Growable array-backed `List` & iterator.
- [linked_list](spec--solixlib--collections--linked_list) — Doubly linked list with `weak` parent/prev links (`LinkedList`).
- [stack](spec--solixlib--collections--stack) — LIFO `Stack` collection & iterator.
- [queue](spec--solixlib--collections--queue) — FIFO `Queue` collection.
- [deque](spec--solixlib--collections--deque) — Double-ended `Deque` collection.
- [priority_queue](spec--solixlib--collections--priority_queue) — Binary-heap `PriorityQueue`.
- [circular_buffer](spec--solixlib--collections--circular_buffer) — Fixed-capacity ring buffer `CircularBuffer`.
- [hash_map](spec--solixlib--collections--hash_map) — Open-addressed hash map `HashMap`.
- [tree_map](spec--solixlib--collections--tree_map) — Balanced ordered tree map with `weak` parent references (`TreeMap`).
- [hash_set](spec--solixlib--collections--hash_set) — Hash-backed unique set `HashSet`.
- [tree_set](spec--solixlib--collections--tree_set) — Ordered balanced tree set `TreeSet`.
- [bit_set](spec--solixlib--collections--bit_set) — Compact bit-vector `BitSet`.
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Native `__native_solixlib` backing boundary.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent stdlib tree.
- [Generics Guide](guide--10_generics) — Generic collections tutorial.
