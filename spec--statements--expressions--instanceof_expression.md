> **Documentation Snapshot:** Published for **Solix v2.0.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v2.0.1/docs/spec/statements/expressions/instanceof_expression.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# InstanceOfExpression

## 1. Overview & Purpose

An `InstanceOfExpression` (`obj instanceof TargetType`) queries whether an instance inherits from or implements a type. Returns `true` on match, and `false` otherwise (or if `obj == null`).

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
bool is_dog = a instanceof Dog;
```

```bytecode
// Compiled VM Bytecode
// (Register r1 holds local variable)
INSTANCEOF <Dog_vtable_id>  // Pushes bool to stack
Mov r2, r7
```
