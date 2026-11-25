> **Documentation Snapshot:** Published for **Solix v2.0.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v2.0.1/docs/spec/statements/declarations/interface_declaration.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# InterfaceDeclaration

## 1. Overview & Purpose

An `InterfaceDeclaration` defines an abstract behavioral contract that implementing classes must satisfy. Interfaces declare method signatures without bodies. Classes can implement multiple interfaces.

Interface variables are reference types managed by ARC. Methods called on interface references are dispatched dynamically at runtime.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### How It Compiles
1. The compiler verifies in Pass 2 that every implementing class provides concrete implementations for all interface signatures.
2. Invocations on interface references emit `CALL_VIRTUAL` referencing the interface method slot.
