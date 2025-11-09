# Solution: Slices Basics

```rust
fn first_word(s: &str) -> &str {
    for (i, &byte) in s.as_bytes().iter().enumerate() {
        if byte == b' ' {
            return &s[0..i];
        }
    }
    &s[..]
}

fn main() {
    let s = String::from("hello world rust");
    let word = first_word(&s);
    println!("{}", word);
}
```

## Explanation

**String slices:**
- `&str` is a reference to part of a String
- `&s[0..5]` creates a slice
- `&s[..]` is the entire string

**Why slices are safe:**
- Slices are tied to the source string's lifetime
- Compiler prevents dangling slices

**Shorter solution:**
```rust
fn first_word(s: &str) -> &str {
    s.split_whitespace().next().unwrap_or("")
}
```
