> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/04_variables_and_types.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 04. Variables & Types

> [!TIP]
> This showcase highlights everyday local variables, constants, primitives, tuples, and arrays. For exact type rules and storage widths, see [Static Type System](spec--language--types).

## Showcase

```solix
package guide.variables;

import solix.io.Console;

public class Main {
    public static int32 main() {
        const int32 max_users = 100;
        int64 timestamp_ms = 1_700_000_000L;
        float64 ratio = 0.75;
        bool is_active = true;
        char initial = 'S';
        string greeting = "Solix";
        int32[] scores = [10, 20, 30];
        (int32, bool) pair = (42, true);

        Console::println(greeting + " max=" + max_users);
        return 0;
    }
}
```

## Explicit Conversion (`cast`)

```solix
float64 measured = 12.75;
int32 truncated = cast(measured, int32);
```

---

## Next & Further Reading
- Next Tutorial: [Control Flow](guide--05_control_flow)
- Deep Reference: [Static Type System](spec--language--types) · [Primitives Index](spec--language--primitives--README) · [Variable Declaration](spec--language--statements--declarations--variable) · [Solixlib Core Primitives](spec--solixlib--core--primitives)
