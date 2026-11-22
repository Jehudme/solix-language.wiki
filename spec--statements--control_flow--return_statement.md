> **Documentation Snapshot:** Published for **Solix v1.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.9.0/docs/spec/statements/control_flow/return_statement.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# ReturnStatement

## 1. Overview & Purpose

A `ReturnStatement` (`return;` or `return expr;`) exits the current subroutine, unwinds all active lexical scopes, decrements instance receiver `this` and reference parameters, and yields an optional return value to the caller.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
int32 compute() {
    String temp = new String("val");
    return 42;
}
```

```bytecode
// Compiled VM Bytecode
// 1. Evaluate Return Value
LoadI32 r0, 42           // Pushed to top of stack

// 2. Unwind Intermediate Blocks
// (Register r1 holds local variable)                 // Load temp
DEC_REF                     // Destroy temp without disturbing 42!

// 3. Subroutine Frame Cleanup
// (Decrements parameters and 'this' if instance method)

// 4. Return to Caller
Ret r0
```
