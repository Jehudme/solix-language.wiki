> **Documentation Snapshot:** Published for **Solix v1.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.9.0/docs/spec/statements/control_flow/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Control Flow Statement Specifications

Control-flow graph structure, ARC scope cleanup, jump emission, and exception table generation.

- [`block_statement.md`](spec--statements--control_flow--block_statement) — Lexical scope boundaries and automatic ARC cleanup
- [`variable_declaration.md`](spec--statements--control_flow--variable_declaration) — Local slot allocation for scalar and reference types
- [`expression_statement.md`](spec--statements--control_flow--expression_statement) — Side-effect evaluation and temporary reference drops
- [`if_statement.md`](spec--statements--control_flow--if_statement) — Predicate branching and short-circuit lowering
- [`while_statement.md`](spec--statements--control_flow--while_statement) — Pre-tested loop emission
- [`do_while_statement.md`](spec--statements--control_flow--do_while_statement) — Post-tested single-execution loop emission
- [`for_statement.md`](spec--statements--control_flow--for_statement) — Counted loops and `ForLoopI32` superinstruction lowering
- [`switch_statement.md`](spec--statements--control_flow--switch_statement) — Multi-way case matching and fall-through rules
- [`break_statement.md`](spec--statements--control_flow--break_statement) — Non-local loop/switch exit and intermediate ARC release
- [`continue_statement.md`](spec--statements--control_flow--continue_statement) — Loop iteration advancement and scope cleanup
- [`return_statement.md`](spec--statements--control_flow--return_statement) — Frame exit, owned return optimization, and parameter release
- [`throw_statement.md`](spec--statements--control_flow--throw_statement) — Exception raising and stack unwinding entry
- [`try_catch_finally_statement.md`](spec--statements--control_flow--try_catch_finally_statement) — Zero-cost exception handler tables and `finally` guarantees
- [`intrinsics.md`](spec--statements--control_flow--intrinsics) — Built-in `assert` and `exit` runtime intrinsics
