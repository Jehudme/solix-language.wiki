> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/03_hello_world.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 03. Step-by-Step Hello World Project

> [!TIP]
> Follow these four steps to create, build, and execute your first Solix package. See [Language Architecture](architecture--language) for grammar details.

## Step 1: Scaffold the Project

```bash
solix new hello_solix
cd hello_solix
```

This generates `manifest.yaml` and `src/main.slx`.

## Step 2: Edit `src/main.slx`

```solix
package hello_solix;

import solix.io.Console;

public class Main {
    public static int32 main() {
        Console::println("Hello from Solix!");
        return 0;
    }
}
```

## Step 3: Check & Build

```bash
solix check
solix build
```

## Step 4: Run

```bash
solix run package build/release/hello_solix.slxp
```

Expected output:
```text
Hello from Solix!
```

---

## Next & Further Reading
- Next Tutorial: [Variables & Types](guide--04_variables_and_types)
- Deep Reference: [CLI Overview](guide--02_cli_overview) · [Language Architecture](architecture--language) · [Solixlib Console Spec](spec--solixlib--io--console)
