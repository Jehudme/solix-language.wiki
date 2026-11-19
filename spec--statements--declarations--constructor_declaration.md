> **Documentation Snapshot:** Published for **Solix v1.6.3** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.6.3/docs/spec/statements/declarations/constructor_declaration.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# ConstructorDeclaration

## 1. Overview & Purpose

A `ConstructorDeclaration` initializes newly allocated class instances on the heap. Constructors share the exact name of their class and support member initializer lists (`: super(args), field(val)`).

Register slot 0 is assigned to `this`. If a class does not declare a constructor, the compiler automatically synthesizes a default parameterless constructor.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
class Point {
    int32 x_coord;
    Point(int32 x_coord) : x(x) {}
}
```

```bytecode
// Compiled VM Bytecode (Point constructor)
// (Register r1 holds local variable)                 // Load parameter 'x'
// (Register r0 holds local variable)                 // Load 'this' (slot 0)
SET_PROPERTY 0              // this.x = x
Ret r0
```
