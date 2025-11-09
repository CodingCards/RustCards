# Solution: Control Flow

```rust
fn main() {
    for i in 1..=10 {
        if i % 3 == 0 && i % 5 == 0 {
            println!("FizzBuzz");
        } else if i % 3 == 0 {
            println!("Fizz");
        } else if i % 5 == 0 {
            println!("Buzz");
        } else {
            println!("{}", i);
        }
    }
}
```

## Explanation

**For loops:**
- `1..=10` is an inclusive range (1 to 10)
- `1..10` would be exclusive (1 to 9)

**Conditionals:**
- `if-else if-else` chain
- `%` is the modulo operator
- `&&` is logical AND

**Key patterns:**
- Check more specific conditions first
- FizzBuzz must come before Fizz or Buzz

**Alternative with match:**
```rust
for i in 1..=10 {
    match (i % 3, i % 5) {
        (0, 0) => println!("FizzBuzz"),
        (0, _) => println!("Fizz"),
        (_, 0) => println!("Buzz"),
        (_, _) => println!("{}", i),
    }
}
```
