> **Documentation Snapshot:** Published for **Solix v3.1.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.0/docs/spec/statements/expressions/array_creation_expression.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# ArrayCreationExpression

## 1. Overview & Purpose

An `ArrayCreationExpression` (`new Type[size]`) allocates a contiguous array buffer on the heap. Arrays are reference types governed by ARC.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
int32[] arr = new int32[10];
```

```bytecode
// Compiled VM Bytecode
LoadI32 r0, 10
ALLOC_STATIC 4              // Allocates array buffer (element size 4)
Mov r1, r0                 // Stored into arr
```
