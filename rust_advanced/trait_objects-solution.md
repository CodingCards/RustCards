# Solution: Trait Objects

```rust
trait Draw {
    fn draw(&self);
}

struct Circle {
    radius: f64,
}

struct Square {
    side: f64,
}

impl Draw for Circle {
    fn draw(&self) {
        println!("Drawing circle with radius {}", self.radius);
    }
}

impl Draw for Square {
    fn draw(&self) {
        println!("Drawing square with side {}", self.side);
    }
}

fn main() {
    let shapes: Vec<Box<dyn Draw>> = vec![
        Box::new(Circle { radius: 5.0 }),
        Box::new(Square { side: 10.0 }),
    ];

    for shape in shapes {
        shape.draw();
    }
}
```

## Explanation

**Trait objects:**
- `dyn Draw` is a trait object
- Enables runtime polymorphism
- Dynamic dispatch (small performance cost)

**vs Generics:**
- Generics: Static dispatch (monomorphization)
- Trait objects: Dynamic dispatch
- Use trait objects when types differ at runtime
