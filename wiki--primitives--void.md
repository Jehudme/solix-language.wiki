> **Documentation Snapshot:** Published for **Solix v3.2.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.2.0/docs/wiki/primitives/void.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# Primitive Void Reference

The `void` type signifies the absence of a value:
* **Function Returns:** Indicates that a function returns no value (`void main()`).
* **Invariants:** Cannot be used as a variable type, struct field, or generic type argument (`void invalid_var;` is compile error `E0254`).

```solix
public void log_event(string message) {
    solix::io::Console::println(message);
}
```

## Further Reading

* [Built-in Primitives Index](wiki--primitives--README): Overview of all primitive types.
* [Tuples Reference](wiki--primitives--tuples): Structural composite values.
* [Functions Guide](guide--07_functions_and_lambdas): Function declarations and return types.
