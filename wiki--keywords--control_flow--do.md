> **Documentation Snapshot:** Published for **Solix v1.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.9.0/docs/wiki/keywords/control_flow/do.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `do`

## 1. Summary & Classification

| Property | Value |
|----------|-------|
| Keyword | `do` |
| Category | Control Flow |
| Context | Statement position inside method or constructor bodies |
| Related | [`while`](wiki--keywords--control_flow--while), [`break`](wiki--keywords--control_flow--break), [`continue`](wiki--keywords--control_flow--continue) |

`do` begins a post-condition loop. Unlike `while`, the body of a `do` loop executes unconditionally on the first iteration; the condition is evaluated only after each execution of the body. This guarantees that the body runs at least once regardless of the condition, making `do` the natural choice for read-parse loops and user-input validation.

## 2. Permitted Contexts (Syntax & Grammar)

```
DoStatement
    : 'do' Block 'while' '(' Expression ')' ';'
    ;
```

- The body block appears before the `while` clause.
- The trailing semicolon after the closing `)` is mandatory.
- The condition must be parenthesised and of type `bool`.

## 3. Semantics & Compiler Rules

- The body is always executed at least once.
- After the body, the condition is evaluated; if `true`, the body runs again.
- `break` exits the loop; `continue` skips the remainder of the body and proceeds to condition evaluation.
- A constant `true` condition triggers **W0310** (`infinite loop detected`) unless the body always exits via `break` or `throw`.

## 4. Code Examples

### Basic Usage

```solix
package solix.example;

import solix.io.Console;

public class RepeatDemo {
    public static int32 sumUntilZero(int32[] values) {
        int32 index = 0;
        int32 sum = 0;
        do {
            sum = sum + values[index];
            index = index + 1;
        } while (index < values.length && values[i - 1] != 0);
        return sum;
    }
}
```

### Idiomatic Usage

```solix
package solix.example;

import solix.io.Console;
import solix.io.Terminal;

public class InputValidator {
    public static int32 readPositive(Terminal term) {
        int32 value;
        do {
            Console::println("Enter a positive integer: ");
            value = term.readInt();
            if (value <= 0) {
                Console::println("Invalid input, please try again.");
            }
        } while (value <= 0);
        return value;
    }
}
```

## 5. Common Pitfalls & Compiler Diagnostics

| Mistake | Compiler Diagnostic |
|---------|---------------------|
| Missing semicolon after `while (cond)` | **E0220** `expected ';' after 'do-while' condition` |
| Non-`bool` condition | **E0201** `condition must be of type 'bool', found '<type>'` |
| Omitting braces around body | **E0202** `expected '{' to begin 'do' body` |
| Writing `do while` without a condition | **E0221** `expected '(' after 'while' in 'do-while'` |

## 6. Related Keywords & Guides

- [`while`](wiki--keywords--control_flow--while) — pre-condition loop; body may not execute at all
- [`for`](wiki--keywords--control_flow--for) — counted loop
- [`break`](wiki--keywords--control_flow--break) — exits the loop
- [`continue`](wiki--keywords--control_flow--continue) — skips to condition evaluation
