# Solution: Enums Basics

```rust
enum TrafficLight {
    Red,
    Yellow,
    Green,
}

impl TrafficLight {
    fn duration(&self) -> u32 {
        match self {
            TrafficLight::Red => 60,
            TrafficLight::Yellow => 10,
            TrafficLight::Green => 90,
        }
    }
}

fn main() {
    let light = TrafficLight::Green;
    println!("Duration: {} seconds", light.duration());
}
```

## Explanation

**Enum definition:**
- `enum` defines a type with multiple variants
- Variants are accessed with `::`

**Match expression:**
- `match` handles all variants exhaustively
- Compiler ensures all cases are covered
- Each arm returns a value

**Key concepts:**
- Enums represent one of several possibilities
- Match expressions are type-safe
- Must handle all variants (exhaustive)

**Enums with data:**
```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
}
```
