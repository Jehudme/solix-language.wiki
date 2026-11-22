> **Documentation Snapshot:** Published for **Solix v1.8.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.8.0/docs/spec/statements/expressions/identifier_expression.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# IdentifierNode

## 1. Overview & Purpose

An `IdentifierNode` represents a named reference to a local variable, function parameter, class field, global variable, or type.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
int32 y_coord = x;
```

```bytecode
// Compiled VM Bytecode
// (Register r1 holds local variable)                 // Resolves 'x' to slot 1 and loads value
Mov r2, r7                 // Stores into 'y'
```
