> **Documentation Snapshot:** Published for **Solix v1.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.9.0/docs/spec/statements/expressions/array_access_expression.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# ArrayAccessExpression

## 1. Overview & Purpose

An `ArrayAccessExpression` (`arr[index]`) accesses or modifies an element in an array. The VM enforces runtime bounds checking, raising `IndexOutOfBoundsException` on violation.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
int32 val = arr[2];
arr[2] = 50;
```

```bytecode
// Compiled VM Bytecode
// Read
// (Register r1 holds local variable)                 // arr
LoadI32 r0, 2            // index
GET_ARRAY                   // Bounds checks & reads element
Mov r2, r0                 // val

// Write
LoadI32 r1, 50           // value
// (Register r1 holds local variable)                 // arr
LoadI32 r2, 2            // index
SET_ARRAY                   // Bounds checks & writes element
```
