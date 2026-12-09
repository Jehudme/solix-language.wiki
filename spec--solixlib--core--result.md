> **Documentation Snapshot:** Published for **Solix v3.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.8.0/docs/spec/solixlib/core/result.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `solix.core` — Result

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `solixlib` |
| **Status** | Normative Reference |
| **Source Scope** | [`libraries/solixlib/src/core/Result.slx`](https://github.com/Jehudme/solix-language/blob/v3.8.0/libraries/solixlib/src/core/Result.slx) |
| **Last Verified** | `2026-12-04` |

## Summary

`Result<T, E>` is a generic discriminated-outcome container in `solix.core` (implementing `IStringable`) that represents either a successful computation holding a value of type `ValueType` (`T`) or a failure holding a typed error payload of type `ErrorType` (`E`). By encoding fallibility directly in a method's return type, `Result<T, E>` enables explicit, composable error propagation without unwinding the call stack through `throw`/`catch` blocks.

Implemented in 100% pure Solix bytecode with zero native FFI dependencies, `Result<T, E>` stores three public fields: `public T ok_value`, `public E error_value`, and `public bool is_ok_flag`. Under deterministic Automatic Reference Counting (ARC), each `Result<T, E>` instance retains a strong reference only to the populated branch (`ok_value` when created via `Result::ok`, or `error_value` when created via `Result::err`), leaving the inactive field at its default zero/`null` state until the `Result<T, E>` object is reclaimed.

> [!NOTE]
> Use `Result<T, E>` when callers need structured error context (`E`) for recoverable failures; use [`Optional<T>`](spec--solixlib--core--optional) when a missing value carries no error detail, and [`Exception`](spec--solixlib--core--exceptions) subclasses when an error should unwind the call stack.

## Method Summary

| Method / Member | Returns | Throws / Traps | Description |
| :--- | :--- | :--- | :--- |
| `ok_value` / `error_value` / `is_ok_flag` | `T` / `E` / `bool` | — | Public fields storing the active payload and discriminant flag. |
| `Result()` | `Result<T, E>` | — | Default constructor initializing `is_ok_flag = false`. |
| `Result::ok(T value)` / `Result::err(E error)` | `Result<T, E>` | — | Static factories constructing a success (`Ok`) or failure (`Err`) outcome. |
| `is_ok()` / `is_err()` | `bool` | — | Queries whether the outcome holds an `Ok` or `Err` payload. |
| `unwrap()` | `T` | `InvalidOperationException` | Returns `ok_value` or throws when `is_err()`. |
| `unwrap_err()` | `E` | `InvalidOperationException` | Returns `error_value` or throws when `is_ok()`. |
| `unwrap_or(T fallback)` | `T` | — | Returns `ok_value` if `is_ok()`, otherwise `fallback`. |
| `to_string()` | `String` | — | Formats `"Ok(<ok_value>)"` or `"Err(<error_value>)"`. |

## Constructors, Public Fields, and Static Factories

`Result<T, E>` exposes a single default constructor, three public state fields, and two static factory methods:

```solix
public T ok_value
public E error_value
public bool is_ok_flag
public Result()
public static Result<T, E> ok(T value)
public static Result<T, E> err(E error)
```

The default constructor `Result()` initializes `this.is_ok_flag = false` with default-initialized `ok_value` and `error_value`. Idiomatic user code constructs instances exclusively through the static factories: `Result::ok(T value)` allocates a `Result<T, E>`, sets `result.ok_value = value`, and sets `result.is_ok_flag = true`; `Result::err(E error)` allocates a `Result<T, E>`, sets `result.error_value = error`, and sets `result.is_ok_flag = false`.

## State Predicates, Unwrapping, and Stringification

Callers inspect the active variant and extract values using two predicates, three unwrapping methods, and `to_string()`:

```solix
public bool is_ok()
public bool is_err()
public T unwrap()
public E unwrap_err()
public T unwrap_or(T fallback)
public String to_string()
```

`is_ok()` returns `this.is_ok_flag`, and `is_err()` returns `!this.is_ok_flag`. `unwrap()` returns `this.ok_value` when `is_ok_flag` is `true`; if called on an error result, it throws [`InvalidOperationException`](spec--solixlib--core--exceptions) with the message `"Called Result::unwrap() on an Err value: " + this.error_value`. Symmetrically, `unwrap_err()` returns `this.error_value` when `is_ok_flag` is `false`, and throws `InvalidOperationException` with `"Called Result::unwrap_err() on an Ok value: " + this.ok_value` when called on a success result.

> [!WARNING]
> Both `unwrap()` and `unwrap_err()` throw `InvalidOperationException` when invoked on the wrong variant. Always check `is_ok()` / `is_err()` first or use `unwrap_or(fallback)` when a default value is acceptable.

For non-throwing extraction, `unwrap_or(T fallback)` returns `this.ok_value` if `is_ok_flag` is `true` and `fallback` otherwise. Finally, `to_string()` (implementing `IStringable`) formats `Result::Ok(<ok_value>)` when `is_ok_flag` is `true` or `Result::Err(<error_value>)` when `false`.

## Usage Example

```solix
package examples.core.result;

import solix.core.InvalidOperationException;
import solix.core.Result;
import solix.core.String;
import solix.io.Console;

public class Main {
    public static Result<int32, String> safe_divide(int32 numerator, int32 denominator) {
        if (denominator == 0) {
            return Result::err(new String("division by zero"));
        }
        return Result::ok(numerator / denominator);
    }

    public static int32 main() {
        Result<int32, String> valid_outcome = Main::safe_divide(84, 2);
        Result<int32, String> failed_outcome = Main::safe_divide(10, 0);

        if (valid_outcome.is_ok()) {
            Console::println("Quotient: " + valid_outcome.unwrap());
        }

        int32 fallback_value = failed_outcome.unwrap_or(-1);
        Console::println("Fallback: " + fallback_value);

        try {
            int32 impossible = failed_outcome.unwrap();
            Console::println("Unreachable: " + impossible);
        } catch (InvalidOperationException op_error) {
            Console::println("Caught unwrap trap: " + op_error.get_message());
        }
        return 0;
    }
}
```

---

## References

### Uses / Redirects To
- [Core Index](spec--solixlib--core--README) — Parent `solix.core` package overview and type directory.
- [`optional`](spec--solixlib--core--optional) — Companion container for nullable/absent values without an error payload.
- [`interfaces`](spec--solixlib--core--interfaces) — Defines `IStringable` implemented by `Result<T, E>`.
- [`exceptions`](spec--solixlib--core--exceptions) — Defines `InvalidOperationException` thrown by `unwrap()` and `unwrap_err()`.
- [`string`](spec--solixlib--core--string) — Return type of `to_string()`.

### Used By / Referenced From
- [Core Index](spec--solixlib--core--README) — Indexes `result.md` as the typed success/error outcome specification.
