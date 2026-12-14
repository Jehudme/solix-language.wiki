> **Documentation Snapshot:** Published for **Solix v3.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.9.0/docs/spec/solixlib/collections/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Generic Collections Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/`](https://github.com/Jehudme/solix-language/blob/v3.9.0/libraries/solixlib/src/collections) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix.collections` package provides the standard generic container, adapter, and sequence-algorithm layer of the Solix Standard Library (`solixlib`). Every data structure in this module is implemented in pure Solix bytecode on top of [`solix.core`](spec--solixlib--core--README) primitives, core interfaces, and exception types, without delegating to `__native_solixlib` FFI bridges. Because collections are parameterized over arbitrary value and reference types, they participate directly in the runtime's deterministic Automatic Reference Counting (ARC) memory model, retaining strong references to stored elements and clearing backing slots or breaking back-pointer cycles when elements are removed or containers are destroyed.

All containers and adapters in `solix.collections` build on a unified contract hierarchy defined in [`interfaces.md`](spec--solixlib--collections--interfaces), which separates read-only traversal (`IIterator<T>`, `IIterable<T>`, `IReadOnlyCollection<T>`) from mutable sequence, double-ended, set, and associative operations (`ICollection<T>`, `IList<T>`, `IDeque<T>`, `ISet<T>`, `IMap<K, V>`). Sequence equality, string formatting, sorting, and binary search are centralized in [`Collections`](spec--solixlib--collections--collections_util) and [`Algorithms`](spec--solixlib--collections--algorithms), ensuring consistent behavior across array-backed, node-backed, hashed, and tree-ordered containers.

> [!NOTE]
> Pure Solix collections rely on [`Primitives`](spec--solixlib--core--primitives) for generic fallback hashing (`Primitives::hash_any<T>`) and [`String`](spec--solixlib--core--string) / [`StringBuilder`](spec--solixlib--core--string_builder) for element rendering, while native FFI boundaries for I/O, compression, and cryptography are documented separately in [Native Companion](spec--solixlib--packaging--native_companion).

Choosing a collection depends on access pattern, ordering guarantees, and memory layout. Contiguous array-backed containers ([`List`](spec--solixlib--collections--list), [`Stack`](spec--solixlib--collections--stack), [`Queue`](spec--solixlib--collections--queue), [`Deque`](spec--solixlib--collections--deque), [`PriorityQueue`](spec--solixlib--collections--priority_queue), [`CircularBuffer`](spec--solixlib--collections--circular_buffer)) optimize cache locality and indexed or amortized-end operations. Node-linked and balanced-tree containers ([`LinkedList`](spec--solixlib--collections--linked_list), [`TreeMap`](spec--solixlib--collections--tree_map), [`TreeSet`](spec--solixlib--collections--tree_set)) use explicit `weak` back-references (`previous_node` and `parent_node`) so cyclic node graphs never leak under ARC, while [`HashMap`](spec--solixlib--collections--hash_map) and [`HashSet`](spec--solixlib--collections--hash_set) provide amortized constant-time lookup via separate chaining.

## Module Types

| Spec | Description |
| :--- | :--- |
| [`interfaces`](spec--solixlib--collections--interfaces) | Core generic contracts: `IIterator`, `IIterable`, `IReadOnlyCollection`, `ICollection`, `IList`, `IDeque`, `ISet`, and `IMap`. |
| [`algorithms`](spec--solixlib--collections--algorithms) | Generic sorting, binary search, and sequence manipulation routines in `Algorithms`. |
| [`collections_util`](spec--solixlib--collections--collections_util) | Static equality (`Collections::are_equal`) and iterable formatting (`Collections::to_string`) helpers. |
| [`key_value_pair`](spec--solixlib--collections--key_value_pair) | Ordered `KeyValuePair<K, V>` tuple class returned by map entry views. |
| [`list`](spec--solixlib--collections--list) | Growable array-backed `List<T>` and `ListIterator<T>` with functional combinators and sorting. |
| [`linked_list`](spec--solixlib--collections--linked_list) | Doubly linked `LinkedList<T>`, `LinkedListNode<T>` (with `weak` `previous_node`), and `LinkedListIterator<T>`. |
| [`stack`](spec--solixlib--collections--stack) | LIFO `Stack<T>` collection and `StackIterator<T>`. |
| [`queue`](spec--solixlib--collections--queue) | FIFO `Queue<T>` collection. |
| [`deque`](spec--solixlib--collections--deque) | Double-ended `Deque<T>` collection. |
| [`priority_queue`](spec--solixlib--collections--priority_queue) | Binary-heap `PriorityQueue<T>`. |
| [`circular_buffer`](spec--solixlib--collections--circular_buffer) | Fixed-capacity ring buffer `CircularBuffer<T>`. |
| [`hash_map`](spec--solixlib--collections--hash_map) | Separate-chaining `HashMap<K, V>` with 75% load-factor resizing and custom hasher/equality hooks. |
| [`tree_map`](spec--solixlib--collections--tree_map) | AVL-balanced ordered `TreeMap<K, V>` with `weak` parent links and navigable key queries. |
| [`hash_set`](spec--solixlib--collections--hash_set) | `HashMap`-backed unique `HashSet<T>`, `HashSetIterator<T>`, and algebraic set operations. |
| [`tree_set`](spec--solixlib--collections--tree_set) | `TreeMap`-backed sorted unique `TreeSet<T>`, `TreeSetIterator<T>`, and range `subset` queries. |
| [`bit_set`](spec--solixlib--collections--bit_set) | Compact bit-vector `BitSet`. |

---

## References

### Uses / Redirects To
- [`interfaces`](spec--solixlib--collections--interfaces) — Defines the foundational iterator, collection, list, deque, set, and map interfaces implemented across `solix.collections`.
- [`algorithms`](spec--solixlib--collections--algorithms) — Provides generic sorting and search algorithms invoked by `List::sort` and user code.
- [`collections_util`](spec--solixlib--collections--collections_util) — Supplies `Collections::are_equal` and `Collections::to_string` used by lists, maps, and sets.
- [`key_value_pair`](spec--solixlib--collections--key_value_pair) — Defines `KeyValuePair<K, V>` returned by `IMap::entries` implementations.
- [`list`](spec--solixlib--collections--list) — Specifies the growable array-backed `List<T>` and `ListIterator<T>`.
- [`linked_list`](spec--solixlib--collections--linked_list) — Specifies the doubly linked `LinkedList<T>` with `weak` predecessor links and deterministic destructor cleanup.
- [`stack`](spec--solixlib--collections--stack) — Specifies the LIFO `Stack<T>` container and its iterator.
- [`queue`](spec--solixlib--collections--queue) — Specifies the FIFO `Queue<T>` container.
- [`deque`](spec--solixlib--collections--deque) — Specifies the double-ended `Deque<T>` container.
- [`priority_queue`](spec--solixlib--collections--priority_queue) — Specifies the binary-heap `PriorityQueue<T>` container.
- [`circular_buffer`](spec--solixlib--collections--circular_buffer) — Specifies the fixed-capacity ring buffer `CircularBuffer<T>`.
- [`hash_map`](spec--solixlib--collections--hash_map) — Specifies the separate-chaining `HashMap<K, V>` associative container.
- [`tree_map`](spec--solixlib--collections--tree_map) — Specifies the AVL-balanced ordered `TreeMap<K, V>` associative container.
- [`hash_set`](spec--solixlib--collections--hash_set) — Specifies the hash-backed unique `HashSet<T>` container.
- [`tree_set`](spec--solixlib--collections--tree_set) — Specifies the AVL-ordered unique `TreeSet<T>` container.
- [`bit_set`](spec--solixlib--collections--bit_set) — Specifies the compact bit-vector `BitSet` container.
- [`solix.core`](spec--solixlib--core--README) — Supplies `IStringable`, `IEquatable`, `IHashable`, `IComparable`, `Optional`, `String`, `Primitives`, and exception classes.
- [Packaging Native Companion](spec--solixlib--packaging--native_companion) — Documents the `__native_solixlib` boundary contrasted with pure Solix collections.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Integrates `solix.collections` as the standard container subsystem within the Solix Standard Library.
- [Generics Guide](guide--10_generics) — Introduces generic classes, interfaces, and collection usage in user-facing tutorials.
