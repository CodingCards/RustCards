# Parse int with Result

Write a function `parse_number` that tries to parse a `&str` into `i32` and returns a `Result<i32, String>`.
For "42" it should return `Ok(42)`, for something like "no" it should return an `Err(...)` with an error message.

Starter code:
```rust
fn main() {
    println!("{:?}", parse_number("42"));
    println!("{:?}", parse_number("no"));
}

// TODO: return Result<i32, String>
fn parse_number(s: &str) -> Result<i32, String> {
    // your code
}
```
