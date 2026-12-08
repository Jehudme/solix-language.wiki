> **Documentation Snapshot:** Published for **Solix v3.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.7.0/docs/spec/solixlib/collections/collections_util.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.collections` — Collections Util

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/collections/Collections.slx`](https://github.com/Jehudme/solix-language/blob/v3.7.0/libraries/solixlib/src/collections/Collections.slx) |
| **Last Verified** | `2026-12-04` |

## Summary

The `Collections` class in `solix.collections` provides null-safe static utility helpers shared across container implementations and user code: generic element equality comparison (`Collections::are_equal<T>`) and standardized iterable formatting (`Collections::to_string<T>`). Centralizing these two cross-cutting operations ensures that sequences, sets, and maps apply identical `null`, `String`, and `IEquatable<T>` semantics without duplicating dispatch branches in each container class.

Implemented entirely in pure Solix bytecode, `Collections` declares no instance fields, constructors, or `native` methods. Its helpers operate purely on generic parameters and [`IIterable<T>`](spec--solixlib--collections--interfaces) / [`IIterator<T>`](spec--solixlib--collections--interfaces) contracts from `solix.collections`, delegating string conversion to [`String::from_any<T>`](spec--solixlib--core--string) and buffer assembly to [`StringBuilder`](spec--solixlib--core--string_builder).

Because `Collections` retains no state across calls, it introduces no Automatic Reference Counting (ARC) ownership cycles or persistent heap allocations. Temporary `IIterator<T>` and `StringBuilder` instances created inside `Collections::to_string<T>` are released deterministically as soon as the formatted `String` is returned to the caller.

> [!NOTE]
> Sequence-level mutation, sorting, binary search, and extrema routines live in the companion utility class [`Algorithms`](spec--solixlib--collections--algorithms), while container contracts (`IIterable<T>`, `IIterator<T>`, `ICollection<T>`) are defined in [Collection Interfaces](spec--solixlib--collections--interfaces).

## Method Summary

| Method / Member | Returns | Throws / Traps | Description |
| :--- | :--- | :--- | :--- |
| `Collections::are_equal<T>(T first_item, T second_item)` | `bool` | — | Null-safe generic equality helper dispatching to `IEquatable<T>::equals` when implemented, else `==`. |
| `Collections::to_string<T>(IIterable<T> collection)` | `String` | — | Iterates any `IIterable<T>` and formats elements as `"[a, b, c]"` (`"null"` if `collection == null`). |

## Generic Equality Dispatch (`are_equal<T>`)

`Collections::are_equal<T>` compares two values of generic type `T` while guarding against `null` dereferences and honoring structural equality contracts:

```solix
public static bool are_equal<T>(T first_item, T second_item)
```

Evaluation proceeds in five deterministic steps. First, `if (first_item == second_item)` returns `true`, which handles both identical object references, matching unboxed primitive payloads, and the `(null, null)` case. Second, if either `first_item == null` or `second_item == null`, the method returns `false` without invoking instance methods.

Third, if both operands satisfy `instanceof String`, `are_equal` casts both to [`String`](spec--solixlib--core--string) and returns `((String)first_item).equals((String)second_item)` so distinct `String` objects with identical UTF-8 content compare equal. Fourth, if `first_item instanceof IEquatable`, it delegates to `((IEquatable<T>)first_item).equals(second_item)`. Finally, if neither `String` nor `IEquatable` applies and the references/values were not identical in step one, `are_equal` returns `false`.

> [!IMPORTANT]
> Custom reference classes stored in `List<T>`, `LinkedList<T>`, `HashMap<K, V>`, or `HashSet<T>` must implement `IEquatable<T>` for `Collections::are_equal<T>` to perform structural equality checks; otherwise, equality falls back to reference identity (`==`).

## Iterable Formatting (`to_string<T>`)

`Collections::to_string<T>` formats any [`IIterable<T>`](spec--solixlib--collections--interfaces) sequence into a human-readable bracketed `String`:

```solix
public static String to_string<T>(IIterable<T> collection)
```

When `collection` is `null`, the method returns `new String("null")` immediately without surrounding brackets. For non-null iterables, it allocates a [`StringBuilder`](spec--solixlib--core--string_builder), appends `'['`, acquires `IIterator<T> iterator = collection.iterator()`, and iterates while `iterator != null && iterator.has_next()`.

Each subsequent element is preceded by `", "` (appended as `','` followed by `' '`). If the yielded element `item` is `null`, the literal `"null"` is appended; otherwise `String::from_any<T>(item)` converts the element to text (invoking `IStringable::to_string()` when implemented or formatting primitives and object types according to [`String`](spec--solixlib--core--string) rules). After the iterator is exhausted, `']'` is appended and `builder.to_string()` is returned. An empty non-null iterable produces `"[]"`.

## Usage Example

```solix
package collections_util_demo;

import solix.collections.Collections;
import solix.collections.List;
import solix.core.String;
import solix.io.Console;

public class Main {
    public static int32 main() {
        String left_label = new String("solix");
        String right_label = new String("solix");
        bool strings_match = Collections::are_equal<String>(left_label, right_label);
        Console::println("Strings equal: " + (strings_match ? "true" : "false"));

        List<String> tags = new List<String>();
        tags.add(new String("alpha"));
        tags.add(null);
        tags.add(new String("omega"));

        String rendered = Collections::to_string<String>(tags);
        Console::println("Rendered list: " + rendered);

        List<String> missing_list = null;
        Console::println("Null iterable: " + Collections::to_string<String>(missing_list));
        return 0;
    }
}
```

---

## References

### Uses / Redirects To
- [Collections Index](spec--solixlib--collections--README) — Parent category overview organizing `Collections` alongside container types and `Algorithms`.
- [Collection Interfaces](spec--solixlib--collections--interfaces) — Defines `IIterable<T>` and `IIterator<T>` consumed by `Collections::to_string<T>`.
- [`Algorithms`](spec--solixlib--collections--algorithms) — Companion static utility class for sorting, binary search, and in-place list manipulation.
- [`String`](spec--solixlib--core--string) — Provides `String::equals` and `String::from_any<T>` used by `are_equal` and `to_string`.
- [`StringBuilder`](spec--solixlib--core--string_builder) — Provides buffered text assembly for `Collections::to_string<T>`.

### Used By / Referenced From
- [Collections Index](spec--solixlib--collections--README) — Indexes `Collections` as the shared equality and formatting helper in `solix.collections`.
- [`List`](spec--solixlib--collections--list) — Delegates sequence formatting and element equality checks to `Collections`.
- [`LinkedList`](spec--solixlib--collections--linked_list) — Uses `Collections::are_equal` and `Collections::to_string` for node comparison and rendering.
