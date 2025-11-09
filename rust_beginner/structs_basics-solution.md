# Solution: Structs Basics

```rust
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 {
        self.width * self.height
    }
}

fn main() {
    let rect = Rectangle {
        width: 30,
        height: 50,
    };

    println!("The area is {}", rect.area());
}
```

## Explanation

**Struct definition:**
- `struct` keyword defines a custom data type
- Fields have names and types

**Implementation block:**
- `impl` block contains methods
- `&self` borrows the struct immutably
- Methods are called with dot notation

**Key concepts:**
- Structs group related data
- Methods operate on struct data
- `&self` is a reference to the instance

**Alternative with associated function:**
```rust
impl Rectangle {
    fn new(width: u32, height: u32) -> Rectangle {
        Rectangle { width, height }
    }
}

// Usage: let rect = Rectangle::new(30, 50);
```
