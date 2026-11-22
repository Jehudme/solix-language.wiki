> **Documentation Snapshot:** Published for **Solix v1.9.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v1.9.0/docs/wiki/primitives/booleans.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Booleans Reference

The `bool` type represents logical truth values:
* **Storage Width:** 8 bits (1 byte).
* **Values:** `true` and `false`.
* **Default Value:** `false`.
* **Friendly Alias:** `boolean`.

```solix
bool is_active = true;
bool has_completed = false;
```

## Logical Operators

Booleans support standard logical operations:
* `&&`: Short-circuit logical AND.
* `||`: Short-circuit logical OR.
* `!`: Logical NOT.

## Further Reading

* [Built-in Primitives Index](wiki--primitives--README): Full listing of scalar and composite primitives.
* [Characters Reference](wiki--primitives--chars): Unicode character handling.
* [Control Flow Guide](guide--03_control_flow): Boolean conditions in loops and branching.
