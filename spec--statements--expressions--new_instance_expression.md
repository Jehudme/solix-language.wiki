> **Documentation Snapshot:** Published for **Solix v3.1.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.0/docs/spec/statements/expressions/new_instance_expression.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# NewInstanceExpression

## 1. Overview & Purpose

A `NewInstanceExpression` (`new ClassName(args)`) dynamically allocates memory on the heap, initializes the object header (`ref_count = 1`, `vtable_id`), and invokes the matching constructor.

---

## 2. Compilation & Runtime Mechanics (With Real Bytecode)

### Bytecode Disassembly Example
```solix
// Solix Code
Widget w = new Widget(5);
```

```bytecode
// Compiled VM Bytecode
ALLOC_DYNAMIC 16            // Allocates memory on heap
SET_VTABLE <Widget_vtable_id>
LoadI32 r0, 5            // Argument
CALL Widget.new(int32)      // Runs constructor
Mov r1, r0                 // Stored into w
```
