> **Documentation Snapshot:** Published for **Solix v3.1.1** ([repository source](https://github.com/Jehudme/solix-language/blob/v3.1.1/docs/wiki/keywords/declarations/class.md)). Pinned to an older version? Browse your exact release docs on GitHub at [`tree/<tag>/docs`](https://github.com/Jehudme/solix-language/tags) or run **`solix wiki`** locally to open the offline documentation bundled inside your installed toolchain.

# `class`

## 1. Summary & Classification

| Property | Value |
|----------|-------|
| Keyword | `class` |
| Category | Declaration |
| Context | Top-level in a source file, or as a nested type inside another class |
| Related | [`interface`](wiki--keywords--declarations--interface), [`enum`](wiki--keywords--declarations--enum), [`extends`](wiki--keywords--expressions--extends), [`implements`](wiki--keywords--expressions--implements), [`abstract`](wiki--keywords--modifiers--abstract) |

`class` declares a reference type that encapsulates state (fields) and behaviour (methods and constructors). Solix classes support single inheritance via `extends` and may conform to multiple interfaces via `implements`. Every class that does not explicitly extend another implicitly extends the root class `solix.core.Object`. Instances of a class are allocated on the heap via `new` and are managed by Automatic Reference Counting (ARC).

## 2. Permitted Contexts (Syntax & Grammar)

```
ClassDeclaration
    : Modifier* 'class' Identifier
      ( 'extends' TypeName )?
      ( 'implements' TypeNameList )?
      '{' ClassBody '}'
    ;

ClassBody
    : ( FieldDeclaration | MethodDeclaration | ConstructorDeclaration | ClassDeclaration )*
    ;
```

- A source file may contain at most one `public` top-level class, whose name must match the file name.
- Nested (inner) classes are permitted and inherit the enclosing class's access modifiers scope.

## 3. Semantics & Compiler Rules

- If no constructor is declared, the compiler synthesises a default no-argument constructor.
- A class cannot extend more than one class (`extends` accepts a single type).
- A class may implement any number of interfaces.
- `abstract` classes cannot be instantiated; they may contain abstract methods.
- A non-abstract class must implement all abstract methods inherited from its superclass and all methods declared by its interfaces, or the compiler raises **E0400** (`unimplemented abstract member`).

## 4. Code Examples

### Basic Usage

```solix
package solix.example;

public class Point {
    private float64 coord_x;
    private float64 coord_y;

    public Point(float64 coord_x, float64 coord_y) {
        this.x = x;
        this.y = y;
    }

    public float64 getX() { return x; }
    public float64 getY() { return y; }
}
```

### Idiomatic Usage

```solix
package solix.example;

import solix.io.Console;

public interface Drawable {
    public void draw();
}

public abstract class Shape implements Drawable {
    protected string color;

    public Shape(string color) {
        this.color = color;
    }

    public abstract float64 area();

    public string getColor() {
        return color;
    }
}

public class Circle extends Shape {
    private float64 radius;

    public Circle(float64 radius, string color) {
        super(color);
        this.radius = radius;
    }

    public override float64 area() {
        return 3.14159 * radius * radius;
    }

    public override void draw() {
        Console::println("Drawing circle r=" + radius + " color=" + color);
    }
}
```

## 5. Common Pitfalls & Compiler Diagnostics

| Mistake | Compiler Diagnostic |
|---------|---------------------|
| File name does not match `public class` name | **E0401** `public class 'Foo' must be declared in a file named 'Foo.slx'` |
| More than one `public` class in a file | **E0402** `only one public class per source file is allowed` |
| Non-abstract class with unimplemented abstract methods | **E0400** `class 'Circle' must implement 'area()' from 'Shape'` |
| Circular inheritance | **E0403** `class 'A' cannot extend 'B': circular inheritance detected` |
| Instantiating an abstract class | **E0404** `cannot instantiate abstract class 'Shape'` |

## 6. Related Keywords & Guides

- [`interface`](wiki--keywords--declarations--interface) — declares a purely abstract contract
- [`enum`](wiki--keywords--declarations--enum) — declares a finite set of named constants
- [`abstract`](wiki--keywords--modifiers--abstract) — marks a class or method as abstract
- [`extends`](wiki--keywords--expressions--extends) — specifies the superclass
- [`implements`](wiki--keywords--expressions--implements) — lists implemented interfaces
- [`new`](wiki--keywords--expressions--new) — creates class instances
