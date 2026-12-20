> **Documentation Snapshot:** Published for **Solix v3.10.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.10.1/docs/guide/03_hello_world.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 03. Step-by-Step Hello World Project

> [!TIP]
> Follow these four steps to create, build, and execute your first Solix package. See [Language Architecture](architecture--language) for grammar details.

Solix organizes code into packages described by a `manifest.yaml` file rather than loose top-level scripts. Walking through a minimal Hello World project introduces the standard project layout, source structure, and build-and-run cycle.

## Step 1: Scaffold the Project

Start by generating a new package directory with `solix new` and entering it:

```bash
solix new hello_solix
cd hello_solix
```

This creates `manifest.yaml` (your package name, version, dependencies, and build targets) alongside a starter `src/main.slx` file. See the [New Command Spec](spec--toolchain--commands--new) for scaffolding options.

To add official packages such as the [Solix Standard Library](https://github.com/Jehudme/solix-standart) or [Solix Raylib](https://github.com/Jehudme/solix-raylib), declare `github:` dependencies in `manifest.yaml`:

```yaml
dependencies:
  solix:
    github: Jehudme/solix-standart
    tag: v4.0.0
  raylib:
    github: Jehudme/solix-raylib
    tag: v6.3.0
```

## Step 2: Edit `src/main.slx`

Open `src/main.slx` and replace its contents with the following program:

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

Every Solix file begins with a `package` declaration matching its namespace, followed by any `import` statements. Program execution starts in `Main::main()`, which returns an `int32` exit code (`0` indicates success). Notice that `Console::println(...)` uses `::` rather than `.` because `println` is a static method on `Console`, whereas `.` is reserved for instance members.

> [!NOTE]
> For a complete overview of package declarations and imports, see [Language Architecture](architecture--language).

## Step 3: Check & Build

Before building a distributable package, run `solix check` to type-check your source files without emitting bytecode. Once it passes cleanly, run `solix build` to compile the project into a `.slxp` package under `build/release/`:

```bash
solix check
solix build
```

## Step 4: Run

Execute the compiled package with `solix run package`, which loads `hello_solix.slxp` into the Solix VM and invokes `Main::main()`:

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
- Deep Reference: [CLI Overview](guide--02_cli_overview) · [Language Architecture](architecture--language)
