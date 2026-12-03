> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/08_error_handling.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 08. Error Handling

> [!TIP]
> Throw typed exception classes inheriting from `solix.core.Exception`, catch them in `try`/`catch`/`finally` blocks, or assert invariants cleanly. See [Runtime Unwinding](spec--runtime--memory--unwinding).

## Showcase

```solix
package guide.errors;

import solix.core.Exception;
import solix.core.IllegalArgumentException;
import solix.io.Console;

public class Main {
    public static int32 divide_checked(int32 numerator, int32 denominator) {
        if (denominator == 0) {
            throw new IllegalArgumentException("denominator must be non-zero");
        }
        return numerator / denominator;
    }

    public static int32 main() {
        try {
            int32 quotient = Main::divide_checked(10, 0);
            Console::println("Quotient: " + quotient);
        } catch (IllegalArgumentException arg_err) {
            Console::println("Caught error: " + arg_err.message);
        } finally {
            Console::println("Cleanup always runs.");
        }
        assert(true, "invariant holds");
        return 0;
    }
}
```

---

## Next & Further Reading
- Next Tutorial: [Functions & Lambdas](guide--09_functions_and_lambdas)
- Deep Reference: [`try` Statement](spec--language--statements--control_flow--try) · [Runtime Unwinding](spec--runtime--memory--unwinding) · [Solixlib Exceptions](spec--solixlib--core--exceptions)
