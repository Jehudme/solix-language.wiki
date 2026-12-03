> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/09_functions_and_lambdas.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 09. Functions, Function Pointers & Lambdas

> [!TIP]
> Solix supports static/instance methods, C-style typed function pointers (`RetType(*)(ParamTypes)`), and capture closures (`[captures](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/params) => expr`). See [Lambdas Spec](spec--language--expressions--lambda) and [Function Pointer Spec](spec--language--expressions--function_pointer).

## Showcase

```solix
package guide.functions;

import solix.io.Console;

public class Main {
    public static int32 triple_value(int32 input_val) {
        return input_val * 3;
    }

    public static int32 apply_fn(int32(*transform)(int32), int32 value) {
        return transform(value);
    }

    public static int32 main() {
        int32(*fn_ref)(int32) = Main::triple_value;
        int32 bonus = 5;
        int32(*with_bonus)(int32) = [bonus](int32 item) => item + bonus;

        Console::println("Triple: " + Main::apply_fn(fn_ref, 4));
        Console::println("With bonus: " + Main::apply_fn(with_bonus, 4));
        return 0;
    }
}
```

---

## Next & Further Reading
- Next Tutorial: [Generics](guide--10_generics)
- Deep Reference: [Method Spec](spec--language--statements--declarations--method) · [Function Pointer Spec](spec--language--expressions--function_pointer) · [Lambda Spec](spec--language--expressions--lambda)
