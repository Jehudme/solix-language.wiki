> **Documentation Snapshot:** Published for **Solix v3.4.0** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.4.0/docs/guide/07_memory_and_arc.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# 07. Memory Management & ARC

> [!TIP]
> Solix frees objects deterministically using Automatic Reference Counting (`~ClassName()`) without stop-the-world GC pauses, paired with `weak` fields to break cyclic graphs. See [Runtime Architecture](architecture--runtime) and [ARC Spec](spec--runtime--memory--arc).

## Deterministic Ownership & `weak` Back-References

```solix
package guide.arc_demo;

import solix.io.Console;

public class Node {
    public string label;
    public weak Node parent_node;

    public Node(string node_label) {
        this.label = node_label;
    }

    ~Node() {
        Console::println("Reclaimed node: " + this.label);
    }
}

public class Main {
    public static int32 main() {
        Node root = new Node("root");
        Node child = new Node("child");
        child.parent_node = root;
        return 0; // child and root destructors run deterministically on scope exit
    }
}
```

---

## Next & Further Reading
- Next Tutorial: [Error Handling](guide--08_error_handling)
- Deep Reference: [Runtime Architecture](architecture--runtime) · [ARC Memory Model](spec--runtime--memory--arc) · [`weak` Modifier](spec--language--modifiers--weak) · [Destructor Spec](spec--language--statements--declarations--destructor)
