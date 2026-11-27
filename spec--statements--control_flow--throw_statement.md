> **Documentation Snapshot:** Published for **Solix v3.1.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.1/docs/spec/statements/control_flow/throw_statement.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# ThrowStatement

## 1. Overview & Purpose

A `ThrowStatement` (`throw expr;`) raises a runtime exception, interrupting normal execution and transitioning the VM into the exception unwinding state.

In Solix:
- The thrown value must evaluate to an instance of `std::Exception` (or a subclass). Throwing primitives is illegal.
- The throw instruction jumps directly into the containing block's **Exception Cleanup Segment**, ensuring local variables in the throwing block are deallocated prior to unwinding.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
String msg = new String("error");
throw new std::Exception("boom");
```

```bytecode
// Compiled VM Bytecode
LoadConst r0, 0
CALL std.Exception.new(String)  // Pushes Exception pointer to stack top
Throw r0
Jump <block_cleanup_ip>         // Jump to block cleanup segment to free 'msg'
```
