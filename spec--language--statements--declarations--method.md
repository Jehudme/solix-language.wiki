> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/declarations/method.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Method & Function Declaration

| Field | Value |
| :--- | :--- |
| **Tier** | Leaf Specification |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/declarations.rs`](../../../../../../crates/solix-compilation/src/phases/parser/statements/declarations.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Defines callable code accepting typed parameters (`0..=255` general / fast-path JIT limits) and returning either a typed value or `void`. Top-level `static int32 main()` (or `main(string[] args)`) acts as program entrypoint.

> [!NOTE]
> Permitted Context: **Top-level free functions or inside `class` / `interface`**

## 1. Syntax (EBNF)

```ebnf
method_decl ::= [modifiers] type_annotation ident [generic_params] "(" [param_list] ")" ( block | ";" ) ;
```

## 2. Example

```solix
public int32 add_values(int32 left_val, int32 right_val) {
    return left_val + right_val;
}
```

---

## References

### Uses / Redirects To
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Static Type System](spec--language--types) — Type annotations in declarations.
- [Return Statement](spec--language--statements--control_flow--return) — Returning values to callers.
- [Entry Resolution](spec--runtime--loader--entry_resolution) — `Main::main` entrypoint discovery.
- [Bytecode Emitter](spec--compilation--pipeline--emitter--bytecode_emitter) — Function bytecode & register lowering.

### Used By / Referenced From
- [Declarations Index](spec--language--statements--declarations--README) — Parent declarations group.
- [Statements Index](spec--language--statements--README) — Top-level statement hierarchy.
