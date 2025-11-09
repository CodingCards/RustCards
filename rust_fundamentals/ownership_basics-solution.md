## Solution

```rust
fn main() {
    let s = String::from("Hello, Rust!");
    let len = string_length(s);
    println!("Length: {}", len);
    // println!("String: {}", s); // moved
}

fn string_length(s: String) -> usize {
    s.len()
}
```

Explanation:
- The call moves ownership of `s` into `string_length`.
- After the function returns, `s` is dropped; using it in the caller would be a compile‑time error.
- This prevents use‑after‑free bugs at compile time.

When to borrow instead of move?
- If the caller should keep using the string and the function only reads it, take a reference.
```rust
fn string_length(s: &String) -> usize { s.len() }
```
- Even more idiomatic: accept `&str` so string literals also work.
```rust
fn string_length(s: &str) -> usize { s.len() }
```

Common pitfalls:
- Using `s` after the move.
- Returning a reference to a value created inside the function (dangling).
- Reaching for `clone()` too quickly: it works but costs time/memory. Prefer borrowing when possible.
