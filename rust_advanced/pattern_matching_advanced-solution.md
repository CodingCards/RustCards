# Solution: Advanced Pattern Matching

```rust
fn check_pair(pair: (i32, i32)) {
    match pair {
        (x, y) if (x + y) % 2 == 0 => {
            println!("({}, {}): Sum {} is even", x, y, x + y)
        }
        (x, y) => {
            println!("({}, {}): Sum is odd", x, y)
        }
    }
}

fn main() {
    check_pair((4, 6));
    check_pair((3, 5));
}
```

## Explanation

**Match guards:**
- `if` condition after pattern
- Can use variables from pattern
- Tested after pattern matches

**Advanced patterns:**
```rust
match value {
    n @ 1..=10 => println!("Got {}", n),  // @ binding
    x | y if x == y => {},                 // OR + guard
    (0, x) | (x, 0) => {},                 // Multiple patterns
    _ => {}                                 // Catch-all
}
```
