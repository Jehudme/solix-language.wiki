> **Documentation Snapshot:** Published for **Solix v3.1.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.1/docs/spec/statements/declarations/operator_declaration.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# OperatorDeclaration

## 1. Overview & Purpose

An `OperatorDeclaration` allows user-defined classes to overload arithmetic operators (`+`, `-`, `*`, `/`) and assignment (`=`). Binary operator methods take one parameter, with `this` representing the left-hand operand.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### How It Compiles
When `v1 + v2` is evaluated where `v1` is of class type `Vector`:
```bytecode
// (Register r1 holds local variable)                 // Load v1 (LHS)
// (Register r2 holds local variable)                 // Load v2 (RHS parameter)
CALL_VIRTUAL <operator+_slot>
```
