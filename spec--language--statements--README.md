> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/spec/language/statements/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Statements Specifications Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/mod.rs`](../../../../../crates/solix-compilation/src/phases/parser/statements/mod.rs) |
| **Last Verified** | `2026-12-03` |

## Summary
Organizes Solix's syntactic statements into expression statements, top-level/member/local declarations, and structured control-flow constructs.

## Statement Groups

| Group / Leaf | Scope | Link |
| :--- | :--- | :--- |
| **Expression Statement** | Side-effecting expression evaluation terminated by `;` | [expression_statement.md](spec--language--statements--expression_statement) |
| **Declarations** | Modules (`package`, `import`, `extern_import`), `alias`, types (`class`, `interface`, `enum`, `generic`), members (`field`, `method`, `constructor`, `destructor`, `operator`), & `variable` | [declarations/README.md](spec--language--statements--declarations--README) |
| **Control Flow** | `block`, branches (`if`, `else`, `switch`), loops (`for`, `while`, `do_while`, `break`, `continue`), `return`, exceptions (`try`, `catch`, `finally`, `throw`), `assertion`, & `exit` | [control_flow/README.md](spec--language--statements--control_flow--README) |

---

## References

### Uses / Redirects To
- [Expression Statement](spec--language--statements--expression_statement) — Side-effecting statement wrapper.
- [Declarations Index](spec--language--statements--declarations--README) — All 14 declaration forms.
- [Control Flow Index](spec--language--statements--control_flow--README) — All 16 control-flow statements.
- [Parser Pipeline Stage](spec--compilation--pipeline--parser) — Statement AST construction.

### Used By / Referenced From
- [Language Specs Index](spec--language--README) — Parent language spec index.
- [Parser Pipeline Stage](spec--compilation--pipeline--parser) — Compiler parser target.
- [Expression Statement](spec--language--statements--expression_statement) — Child statement leaf.
- [Declarations Index](spec--language--statements--declarations--README) — Child group.
- [Control Flow Index](spec--language--statements--control_flow--README) — Child group.
