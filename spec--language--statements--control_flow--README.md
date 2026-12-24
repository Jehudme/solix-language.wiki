> **Documentation Snapshot:** Published for **Solix v3.11.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.11.0/docs/spec/language/statements/control_flow/README.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Control Flow Statements Index

| Field | Value |
| :--- | :--- |
| **Tier** | Category Overview |
| **Architecture** | `language` |
| **Status** | Normative Reference |
| **Source Scope** | [`crates/solix-compilation/src/phases/parser/statements/control_flow.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/statements/control_flow.rs), [`crates/solix-compilation/src/phases/parser/parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/parser.rs), [`crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/binder/passes/pass3_type_checking.rs), [`crates/solix-compilation/src/phases/emitter/control_flow.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/emitter/control_flow.rs) |
| **Last Verified** | `2026-12-03` |

## Summary

The control-flow subsystem governs all imperative execution sequencing, conditional and pattern-based branching, iteration, structured exception handling, invariant checking, and termination inside Solix executable bodies. Rooted in the AST structures defined in [`control_flow.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/statements/control_flow.rs) and dispatched through the [`Statement`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/statements/mod.rs) enumeration, these sixteen constructs form one of the three foundational statement families documented under the [Statements Index](spec--language--statements--README), alongside top-level and local [Declarations](spec--language--statements--declarations--README) and side-effecting [Expression Statements](spec--language--statements--expression_statement). Because Solix forbids bare executable statements at file scope (`E0195`) or directly inside class definitions (`E0128`), control-flow statements appear exclusively inside methods, free functions, constructors, destructors, operator overloads, and block-bodied lambdas.

Solix designs its control-flow semantics around static type safety, syntactic clarity, and deterministic resource cleanup. Every conditional predicate in `if`, `while`, `do..while`, `for`, and `assert` strictly requires a `bool` expression (`E0203`), eliminating implicit integer or null truthiness bugs common in C-family languages. Multi-way `switch` statements enforce non-fallthrough execution by default for non-empty `case` clauses, support structural tuple matching (`E0296`) and runtime `instanceof` type patterns (`E0295`), require equality operators (`operator ==` or `operator !=`) on non-string class discriminants (`E0292`), and reject inexhaustive enum switches (`E0322`). Single-statement branch and loop arms further forbid unbraced local variable declarations (`E0120`) so register lifetimes and Automatic Reference Counting (ARC) scopes remain unambiguous at every block boundary.

> [!IMPORTANT]
> Every normal and non-local control-flow exit (`break`, `continue`, `return`, `throw`, and block fallthrough) enforces deterministic ARC reference release and enclosing `finally` execution before transferring control, whereas `exit(code);` immediately halts the virtual machine dispatch loop. Consult [ARC Memory Model](spec--runtime--memory--arc) and [Stack Unwinding](spec--runtime--memory--unwinding) for heap-lifetime invariants.

Across the compiler and runtime pipeline, these sixteen constructs progress through four coordinated stages. During parsing in [`parser.rs`](https://github.com/Jehudme/solix-language/blob/v3.11.0/crates/solix-compilation/src/phases/parser/parser.rs), `ParserState::parse_statement_in_block` constructs each control-flow AST node, guards against invalid context placement (`E0122`, `E0124`, `E0192`), detects misspelled control-flow keywords via Levenshtein recovery (`E0158`), and synchronizes at balanced braces or semicolons via `synchronize_in_block`. During Pass 3 semantic analysis ([Binder Type Checking](spec--compilation--pipeline--binder--type_checking)), `TypeCheckingVisitor` verifies predicate types, loop/switch nesting (`E0316` for misplaced `break`, `E0317` for misplaced `continue` or non-string `assert` messages), definite local initialization (`initialized_locals`), and return completeness (`E0211`–`E0213`). Finally, the [Control Flow Emitter](spec--compilation--pipeline--emitter--control_flow) and [Bytecode Optimizer](spec--compilation--pipeline--optimizer--bytecode_optimizer) lower statements into backpatched jump sequences, `LoopContext` break/continue targets, lexical `OpCode::DecRef` cleanup, exception handler tables, and fused compare-and-branch instructions (`JumpIfLtI32`–`JumpIfNeqI32`, `JumpIfI32Imm`, `ForLoopI32`) executed by the register VM ([Runtime VM ISA](spec--runtime--execution--isa)).

> [!NOTE]
> For end-to-end language rules spanning expressions, lexical tokens, and statement grammars, review [Language Architecture](architecture--language). Readers seeking hands-on examples can start with the [Control Flow Guide](guide--05_control_flow) and [Error Handling Guide](guide--08_error_handling).

## Control Flow Constructs

| Construct | Category | Summary of Semantics & Compilation |
| :--- | :--- | :--- |
| [Block Statement](spec--language--statements--control_flow--block) | Lexical Scope | Compound `{ stmt* }` scope binding local variable lifetimes (`E0202` on same-scope duplicates) and emitting `OpCode::DecRef` on exit. |
| [If Branch Statement](spec--language--statements--control_flow--if) | Conditional Branch | Evaluates a strict `bool` predicate (`E0203`), executes `then_branch` when `true`, and merges definite-assignment state across paths. |
| [Else Branch Clause](spec--language--statements--control_flow--else) | Conditional Branch | Optional fallback arm bound eagerly to the innermost preceding `if` (`else` or `else if`), executing when the predicate evaluates `false`. |
| [Switch Statement](spec--language--statements--control_flow--switch) | Multi-Way Branch | Non-fallthrough dispatch over constants, `null`, enums (`E0322`), `instanceof` patterns (`E0295`), tuples (`E0296`), and classes (`E0292`). |
| [For Loop Statement](spec--language--statements--control_flow--for) | Iteration | Three-clause scoped loop `(init; cond; update) body` with strict `bool` condition and unit-stride `ForLoopI32` fusion. |
| [While Loop Statement](spec--language--statements--control_flow--while) | Iteration | Pre-condition loop repeating `body` while `condition` evaluates `true`, tracking `LoopContext` targets for `break` and `continue`. |
| [Do-While Loop Statement](spec--language--statements--control_flow--do_while) | Iteration | Post-condition loop executing `body` at least once before evaluating its strict `bool` continuation predicate. |
| [Break Statement](spec--language--statements--control_flow--break) | Jump Transfer | Exits the nearest enclosing loop or `switch`, emitting enclosing `finally` blocks and inner-scope `OpCode::DecRef` drops before jumping. |
| [Continue Statement](spec--language--statements--control_flow--continue) | Jump Transfer | Advances to the next iteration step of the nearest enclosing loop (skipping `switch` contexts) after inner `finally` and ARC cleanup. |
| [Return Statement](spec--language--statements--control_flow--return) | Termination | Exits the active callable (`E0211`–`E0213`), runs all active `finally` blocks, releases non-returned ARC locals, and emits `Return` / `ReturnValue`. |
| [Throw Statement](spec--language--statements--control_flow--throw) | Exception Handling | Raises a non-null exception instance (`E0298`, `E0316`) onto the VM unwinder via `OpCode::Throw`, propagating through handler tables. |
| [Try Statement](spec--language--statements--control_flow--try) | Exception Handling | Defines a bytecode PC range guarded by typed `catch` handlers and/or a deterministic `finally` cleanup block. |
| [Catch Clause](spec--language--statements--control_flow--catch) | Exception Handling | Binds an exception matching a target class, interface, or `AssertionError`/`string` tag inside its scoped handler block. |
| [Finally Clause](spec--language--statements--control_flow--finally) | Exception Handling | Executes deterministically on normal `try`/`catch` exit as well as non-local `return`, `break`, `continue`, and uncaught exception unwinds. |
| [Assert Statement](spec--language--statements--control_flow--assertion) | Invariant Check | Evaluates a `bool` predicate (`E0203`) with optional `string` message (`E0317`); on `false`, throws `"AssertionError: ..."` via `OpCode::Throw` (`R0014` if uncaught). |
| [Exit Statement](spec--language--statements--control_flow--exit) | Process Halt | Evaluates an integer exit code (`E0203`) and emits `OpCode::Exit` to halt the VM dispatch loop immediately without running `finally` blocks. |

---

## References

### Uses / Redirects To
- [Block Statement](spec--language--statements--control_flow--block) — Specifies lexical `{ stmt* }` scopes, brace-depth synchronization, and scope-exit ARC reference release.
- [If Branch Statement](spec--language--statements--control_flow--if) — Specifies strict `bool` conditional branching, flow-sensitive initialization merging, and jump emission.
- [Else Branch Clause](spec--language--statements--control_flow--else) — Specifies `else` and `else if` fallback binding, dangling-else resolution, and branch return analysis.
- [Switch Statement](spec--language--statements--control_flow--switch) — Specifies non-fallthrough multi-way dispatch, constant/enum/tuple/`instanceof` patterns, and `E0225`/`E0292`–`E0296`/`E0322` diagnostics.
- [For Loop Statement](spec--language--statements--control_flow--for) — Specifies scoped 3-clause loop syntax, `continue` update targeting, and `ForLoopI32` superinstruction lowering.
- [While Loop Statement](spec--language--statements--control_flow--while) — Specifies pre-condition loop parsing, definite-assignment preservation, and backward jump emission.
- [Do-While Loop Statement](spec--language--statements--control_flow--do_while) — Specifies post-condition loop execution and trailing `JumpIfTrue` lowering.
- [Break Statement](spec--language--statements--control_flow--break) — Specifies innermost loop/switch termination, inner `finally` emission, and scope ARC cleanup.
- [Continue Statement](spec--language--statements--control_flow--continue) — Specifies loop iteration advancement, switch-context bypassing, and scope ARC cleanup.
- [Return Statement](spec--language--statements--control_flow--return) — Specifies callable exit, `finally` return-value snapshotting, `E0211`–`E0213` diagnostics, and `Return`/`ReturnValue` opcodes.
- [Throw Statement](spec--language--statements--control_flow--throw) — Specifies exception object raising (`E0298`, `E0316`) and `OpCode::Throw` dispatch.
- [Try Statement](spec--language--statements--control_flow--try) — Specifies guarded `try` regions and exception handler table registration.
- [Catch Clause](spec--language--statements--control_flow--catch) — Specifies typed exception interception and catch-variable binding.
- [Finally Clause](spec--language--statements--control_flow--finally) — Specifies deterministic cleanup execution across normal and non-local exits.
- [Assert Statement](spec--language--statements--control_flow--assertion) — Specifies runtime boolean invariant checking (`E0317`), `"AssertionError: ..."` emission, and `OpCode::Throw` failure paths.
- [Exit Statement](spec--language--statements--control_flow--exit) — Specifies immediate VM termination via `OpCode::Exit` and integer exit-code propagation.
- [Control Flow Emitter](spec--compilation--pipeline--emitter--control_flow) — Documents AST-to-bytecode lowering, jump backpatching, and `LoopContext` management.
- [Binder Type Checking](spec--compilation--pipeline--binder--type_checking) — Documents Pass 3 statement validation, reachability analysis, and definite assignment tracking.
- [Runtime VM ISA](spec--runtime--execution--isa) — Defines the jump, return, throw, ARC, and exit opcodes targeted by control-flow lowering.

### Used By / Referenced From
- [Statements Index](spec--language--statements--README) — Indexes control flow as one of Solix's three core statement families alongside declarations and expression statements.
- [Language Architecture](architecture--language) — Summarizes Solix's imperative control-flow model and links into this specification directory.
- [Control Flow Guide](guide--05_control_flow) — Teaches idiomatic branching and loops using examples aligned with these normative specifications.
- [Error Handling Guide](guide--08_error_handling) — Demonstrates `try`, `catch`, `finally`, and `throw` usage grounded in these specifications.
