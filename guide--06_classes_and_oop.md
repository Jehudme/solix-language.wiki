> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/06_classes_and_oop.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 06. Classes & Object-Oriented Programming

> [!TIP]
> Solix models data with single-inheritance classes, multi-interface contracts, enums, and explicit separation between static lookup (`::`) and instance access (`.`). See [Declarations Spec](spec--language--statements--declarations--README).

## Showcase

```solix
package guide.oop;

import solix.io.Console;

public enum Role { Admin, Member }

public interface IGreeter {
    void greet();
}

public class User implements IGreeter {
    public string display_name;
    public Role user_role;

    public User(string name_input, Role role_input) {
        this.display_name = name_input;
        this.user_role = role_input;
    }

    ~User() {
        // Deterministic RAII cleanup hook (takes zero modifiers)
    }

    public override void greet() {
        Console::println("Hello, " + this.display_name);
    }
}

public class Main {
    public static int32 main() {
        User account = new User("Ada", Role::Admin);
        account.greet();
        return 0;
    }
}
```

---

## Next & Further Reading
- Next Tutorial: [Memory & ARC](guide--07_memory_and_arc)
- Deep Reference: [Class Spec](spec--language--statements--declarations--class) · [Interface Spec](spec--language--statements--declarations--interface) · [Enum Spec](spec--language--statements--declarations--enum) · [Modifiers Index](spec--language--modifiers--README)
