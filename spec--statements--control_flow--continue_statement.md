> **Documentation Snapshot:** Published for **Solix v3.1.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.1/docs/spec/statements/control_flow/continue_statement.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# ContinueStatement

## 1. Overview & Purpose

A `ContinueStatement` (`continue;`) skips the remainder of the current loop iteration and immediately jumps to the loop's continuation point (the condition check in `while`/`do-while`, or the step expression in `for`).

Intermediate reference variables declared inside the loop body prior to the `continue` statement are cleaned up via `DEC_REF` before the jump occurs.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
while (index < 5) {
    String message = new String("skip");
    index++;
    continue; // Jump to condition
}
```

```bytecode
// Compiled VM Bytecode
// --- Continue Execution ---
// (Register r2 holds local variable)                 // Clean up s
DEC_REF
Jump <loop_condition_ip>    // Jump to condition check
```
