# Solution: Traits - Shared Behavior

```rust
trait Drawable {
    fn draw(&self);
}

struct Circle {
    radius: f64,
}

struct Square {
    side: f64,
}

impl Drawable for Circle {
    fn draw(&self) {
        println!("Drawing a circle with radius {}", self.radius);
    }
}

impl Drawable for Square {
    fn draw(&self) {
        println!("Drawing a square with side {}", self.side);
    }
}

fn main() {
    let circle = Circle { radius: 5.0 };
    let square = Square { side: 10.0 };

    circle.draw();  // "Drawing a circle with radius 5"
    square.draw();  // "Drawing a square with side 10"

    // Using trait objects for polymorphism
    let shapes: Vec<&dyn Drawable> = vec![&circle, &square];
    for shape in shapes {
        shape.draw();
    }
}
```

## How It Works

1. **Trait Definition**: `trait Drawable { fn draw(&self); }` defines the interface
2. **Implementation**: `impl Drawable for Circle` provides the behavior for `Circle`
3. **Method Call**: `circle.draw()` calls the implementation
4. **Trait Objects**: `&dyn Drawable` allows runtime polymorphism

## Generic Functions with Trait Bounds

You can write functions that work with any type implementing a trait:

```rust
fn draw_twice<T: Drawable>(item: &T) {
    item.draw();
    item.draw();
}

// Alternative syntax (where clause)
fn draw_twice<T>(item: &T)
where
    T: Drawable,
{
    item.draw();
    item.draw();
}

// Usage:
draw_twice(&circle);
draw_twice(&square);
```

## Multiple Traits

Types can implement multiple traits:

```rust
trait Resizable {
    fn resize(&mut self, factor: f64);
}

impl Resizable for Circle {
    fn resize(&mut self, factor: f64) {
        self.radius *= factor;
    }
}

// Now Circle implements both Drawable and Resizable
```

## Default Implementations

Traits can provide default method implementations:

```rust
trait Describable {
    fn description(&self) -> String {
        String::from("Some object")  // Default
    }
}

impl Describable for Circle {}  // Uses default

impl Describable for Square {   // Overrides default
    fn description(&self) -> String {
        format!("Square with side {}", self.side)
    }
}
```

## Standard Library Traits

Rust's standard library has many useful traits:

```rust
// Debug - for debug printing with {:?}
#[derive(Debug)]
struct Point { x: i32, y: i32 }

// Clone - for copying
#[derive(Clone)]
struct Data { value: i32 }

// PartialEq - for equality comparison
#[derive(PartialEq)]
struct Id(u32);
```

## Key Takeaway

Traits define shared behavior across types. Use `impl Trait for Type` to implement, generic functions with trait bounds for reusable code, and `dyn Trait` for runtime polymorphism.
