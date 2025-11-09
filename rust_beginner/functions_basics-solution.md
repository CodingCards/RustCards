# Solution: rectangle area

```rust
fn calculate_area(width: i32, height: i32) -> i32 {
    width * height
}

fn main() {
    let area = calculate_area(10, 5);
    println!("Area: {}", area);
}
```

Explanation:
- Parameters require explicit types in Rust (e.g., `width: i32`).
- The last expression without a semicolon is the return value — here `width * height`.
- `println!` replaces `{}` with the value and appends a newline.

Variants:
- An explicit `return` works too, but isn’t needed here.
- Using `usize` can be reasonable if you combine it with indices/lengths later.
