> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/10_generics.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 10. Generics

> [!TIP]
> Parameterize classes, interfaces, type aliases, and methods cleanly with `<TypeParam>`. The compiler monomorphizes every concrete instantiation at compile time. See [Generic Spec](spec--language--statements--declarations--generic) and [Monomorphizer Spec](spec--compilation--pipeline--optimizer--monomorphizer).

## Showcase

```solix
package guide.generics;

import solix.collections.List;
import solix.io.Console;

public class Pair<FirstType, SecondType> {
    public FirstType first;
    public SecondType second;

    public Pair(FirstType first_val, SecondType second_val) {
        this.first = first_val;
        this.second = second_val;
    }
}

public class Main {
    public static int32 main() {
        Pair<string, int32> score_entry = new Pair<string, int32>("Ada", 100);
        List<int32> numbers = new List<int32>();
        numbers.add(score_entry.second);
        Console::println(score_entry.first + ": " + numbers.get(0));
        return 0;
    }
}
```

---

## Next & Further Reading
- Next Tutorial: [Native Extensions in Rust](guide--11_native_rust)
- Deep Reference: [Generic Spec](spec--language--statements--declarations--generic) · [Monomorphizer Spec](spec--compilation--pipeline--optimizer--monomorphizer) · [Solixlib Collections](spec--solixlib--collections--README)
