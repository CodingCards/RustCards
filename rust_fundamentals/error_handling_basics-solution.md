# Solution: Error Handling Basics

```rust
fn parse_number(s: &str) -> Result<i32, String> {
    s.parse::<i32>()
        .map_err(|_| String::from("Invalid number"))
}

fn main() {
    match parse_number("42") {
        Ok(n) => println!("Success: {}", n),
        Err(e) => println!("Error: {}", e),
    }

    match parse_number("abc") {
        Ok(n) => println!("Success: {}", n),
        Err(e) => println!("Error: {}", e),
    }
}
```

## Explanation

**Result type:**
- `Result<T, E>` represents success (`Ok(T)`) or error (`Err(E)`)
- Must handle both cases
- `map_err` transforms error types

**Error handling patterns:**
```rust
// Using match
match result {
    Ok(value) => /* use value */,
    Err(error) => /* handle error */,
}

// Using if let
if let Ok(value) = result {
    // use value
}

// Propagating with ?
fn foo() -> Result<i32, String> {
    let n = parse_number("42")?;
    Ok(n * 2)
}
```
