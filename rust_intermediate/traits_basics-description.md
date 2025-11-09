# Traits – shared behavior

Define a trait `Drawable` with a method `draw()` and implement it for two types: `Circle` and `Square`. Create both, call `draw()` on them, and (bonus) store them as trait objects and iterate.

```rust
trait Drawable {
    // define draw here
}

struct Circle { radius: f64 }
struct Square { side: f64 }

// impls here

fn main() {
    let circle = Circle { radius: 5.0 };
    let square = Square { side: 10.0 };

    circle.draw();
    square.draw();

    let shapes: Vec<&dyn Drawable> = vec![&circle, &square];
    for s in shapes { s.draw(); }
}
```
