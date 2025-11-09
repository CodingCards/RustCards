# Borrowing and references

Write two functions that show borrowing: one reads a string via `&String` and returns its length; the other takes `&mut String` and appends `" world"`. Test both from `main()`.

Starter code:
```rust
fn main() {
    let s = String::from("hello");
    // Your code here
}
```

Expected output:
```
Length: 5
After append: hello world
```
