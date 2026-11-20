> **Documentation Snapshot:** Published for **Solix v1.7.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.7.0/docs/spec/statements/declarations/enum_declaration.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# EnumDeclaration

## 1. Overview & Purpose

An `EnumDeclaration` defines a discrete set of named constant values backed by 64-bit integer values (`int64`). Enums are value types: they incur **zero ARC overhead** and require no heap allocations.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### How It Compiles
Members evaluate to constant integer push instructions:
```solix
// Solix Code
enum Status { PENDING, ACTIVE, DONE }
Status s = Status.ACTIVE;
```

```bytecode
// Compiled VM Bytecode
LoadI64 r0, 1               // Status.ACTIVE is ordinal 1
Mov r1, r7                 // Stored into 's' (value type, 0 ARC)
```
