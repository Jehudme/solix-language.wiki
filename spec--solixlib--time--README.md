> **Documentation Snapshot:** Published for **Solix v3.5.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.5.0/docs/spec/solixlib/time/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Time, Durations & Clocks Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/time/`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/src/time), [`libraries/solixlib/natives/solixlib_native/src/math_time.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/natives/solixlib_native/src/math_time.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The `solix.time` package separates timekeeping into four distinct abstractions—calendar wall-clock timestamps ([`DateTime`](spec--solixlib--time--date_time)), signed nanosecond spans ([`Duration`](spec--solixlib--time--duration)), monotonic clock points ([`Instant`](spec--solixlib--time--instant)), and mutable elapsed-time accumulators ([`Stopwatch`](spec--solixlib--time--stopwatch))—so application code never conflates wall-clock adjustments with steady elapsed intervals. Calendar timestamps anchor to the Unix epoch in millisecond resolution for human-readable dates and ISO-8601 serialization, whereas monotonic clocks anchor to a process-local steady origin in nanosecond resolution so benchmarking, timeouts, and retry backoffs remain immune to NTP jumps or manual clock resets.

At the implementation boundary, [`Duration`](spec--solixlib--time--duration) executes entirely in pure Solix bytecode over a signed `int64` nanosecond count, while [`DateTime`](spec--solixlib--time--date_time), [`Instant`](spec--solixlib--time--instant), and [`Stopwatch`](spec--solixlib--time--stopwatch) delegate host clock queries, calendar decomposition, ISO-8601 formatting, and thread sleeping through `private static native` methods into [`libraries/solixlib/natives/solixlib_native/src/math_time.rs`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/natives/solixlib_native/src/math_time.rs). All four classes are managed under Automatic Reference Counting (ARC) with value-like cloning and zero circular references, ensuring deterministic cleanup across scope exits.

> [!NOTE]
> For details on how `private static native` declarations bind at runtime via `solix_register_natives`, `SolixCValue`, and `SolixVmContext`, see [Native Companion Library (`__native_solixlib`)](spec--solixlib--packaging--native_companion).

## Module Types

| Spec | Backing Source | Description |
| :--- | :--- | :--- |
| [DateTime](spec--solixlib--time--date_time) | [`DateTime.slx`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/src/time/DateTime.slx) | Wall-clock Unix-epoch millisecond timestamps, calendar field decomposition, duration arithmetic, and ISO-8601 formatting. |
| [Duration](spec--solixlib--time--duration) | [`Duration.slx`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/src/time/Duration.slx) | Pure Solix signed 64-bit nanosecond spans, unit factories and conversions, checked division, and operator overloads. |
| [Instant](spec--solixlib--time--instant) | [`Instant.slx`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/src/time/Instant.slx) | Monotonic steady-clock timestamps for non-decreasing elapsed-time measurement and instant arithmetic. |
| [Stopwatch](spec--solixlib--time--stopwatch) | [`Stopwatch.slx`](https://github.com/Jehudme/solix-language/blob/v3.5.0/libraries/solixlib/src/time/Stopwatch.slx) | Mutable start/stop/reset/restart elapsed timer and thread sleep helper backed by the monotonic clock. |

---

## References

### Uses / Redirects To
- [DateTime](spec--solixlib--time--date_time) — Specifies wall-clock `DateTime` construction, calendar components, arithmetic, and ISO-8601 formatting.
- [Duration](spec--solixlib--time--duration) — Specifies signed nanosecond `Duration` spans, unit conversions, and arithmetic operators.
- [Instant](spec--solixlib--time--instant) — Specifies monotonic `Instant` timestamps, elapsed queries, and `Duration` offsets.
- [Stopwatch](spec--solixlib--time--stopwatch) — Specifies mutable `Stopwatch` timer controls and `Stopwatch::sleep`.
- [Native Companion Library (`__native_solixlib`)](spec--solixlib--packaging--native_companion) — Documents the `solixlib_native` C-ABI boundary (`SolixCValue`, `SolixVmContext`, and `solix_register_natives`) backing `math_time.rs`.

### Used By / Referenced From
- [Solixlib Index](spec--solixlib--README) — Parent standard-library domain index routing `solix.time` documentation readers here.
- [DateTime](spec--solixlib--time--date_time) — Leaf specification referencing this category index for sibling clock and duration types.
- [Duration](spec--solixlib--time--duration) — Leaf specification referencing this category index for sibling clock and timestamp types.
- [Instant](spec--solixlib--time--instant) — Leaf specification referencing this category index for sibling duration and timer types.
- [Stopwatch](spec--solixlib--time--stopwatch) — Leaf specification referencing this category index for sibling monotonic and duration types.
