# Ownership basics

Write a function `string_length` that takes a `String` by value and returns its length.
Show that `s` cannot be used after the call by leaving a commented line that would not compile.

Starter code:
```rust
fn main() {
    let s = String::from("Hello, Rust!");
    let len = string_length(s);
    println!("Length: {}", len);

    // This would not compile (moved value):
    // println!("String: {}", s);
}

// TODO
fn string_length(/* s: String */) -> usize {
    // your code
}
```
