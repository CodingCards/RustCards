## Solution

```rust
fn main() {
    println!("{:?}", parse_number("42")); // Ok(42)
    println!("{:?}", parse_number("no")); // Err("invalid digit ...")
}

fn parse_number(s: &str) -> Result<i32, String> {
    s.parse::<i32>().map_err(|e| e.to_string())
}
```

Explanation:
- `parse` returns either `Ok(number)` or `Err(ParseIntError)`. We convert the error with `to_string()` for display.
- Callers must handle both cases — that’s the point of explicit error handling in Rust.

Propagate errors with `?`:
```rust
fn parse_and_double(s: &str) -> Result<i32, String> {
    let n = parse_number(s)?;  // bricht früh ab, wenn Err
    Ok(n * 2)
}
```

Full `match` pattern:
```rust
match parse_number("no") {
    Ok(n) => println!("Parsed: {}", n),
    Err(e) => println!("Error: {}", e),
}
```

Common pitfalls:
- Using `unwrap()`/`expect()` everywhere — it panics on errors. Prefer handling `Result`.
- Swallowing errors (always returning `Ok(0)`) — makes debugging harder.
- Picking a too‑narrow type: for big numbers consider `i64`/`u64`.
