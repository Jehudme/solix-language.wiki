> **Documentation Snapshot:** Published for **Solix v2.0.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v2.0.0/docs/spec/statements/declarations/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Declaration Specifications

Grammar, layout calculation, VTable/ITable generation, and bytecode lowering for nominal declarations.

- [`class_declaration.md`](spec--statements--declarations--class_declaration) — Reference types, single inheritance, and virtual dispatch tables
- [`interface_declaration.md`](spec--statements--declarations--interface_declaration) — Abstract contracts and multiple interface conformance
- [`enum_declaration.md`](spec--statements--declarations--enum_declaration) — Integer-backed discrete enumerations
- [`field_declaration.md`](spec--statements--declarations--field_declaration) — Static, instance, and `weak` cycle-breaking fields
- [`constructor_declaration.md`](spec--statements--declarations--constructor_declaration) — Initializer lists, `super()` chaining, and heap allocation
- [`destructors.md`](spec--statements--declarations--destructors) — Deterministic RAII cleanup and inheritance chaining
- [`method_declaration.md`](spec--statements--declarations--method_declaration) — Static, virtual, and abstract member functions
- [`operator_declaration.md`](spec--statements--declarations--operator_declaration) — Overloaded operators on nominal types
- [`generic_declaration.md`](spec--statements--declarations--generic_declaration) — Generic classes, methods, and AST monomorphization
- [`tuple_primitive.md`](spec--statements--declarations--tuple_primitive) — Structural tuple types and variadic parameter packs
