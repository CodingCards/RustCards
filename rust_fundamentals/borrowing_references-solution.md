# Solution: Borrowing and References

```rust
fn calculate_length(s: &String) -> usize {
    s.len()
}

fn append_world(s: &mut String) {
    s.push_str(" world");
}

fn main() {
    let s = String::from("hello");
    let len = calculate_length(&s);
    println!("Length: {}", len);

    let mut s = s; // Make s mutable
    append_world(&mut s);
    println!("After append: {}", s);
}
```

## Explanation

**Immutable references (`&T`):**
- Can have multiple immutable references
- Read-only access to data
- Original owner retains ownership

**Mutable references (`&mut T`):**
- Only ONE mutable reference at a time
- Can modify the data
- No other references (mutable or immutable) allowed simultaneously

**Borrowing rules:**
1. Either one mutable reference OR any number of immutable references
2. References must always be valid

**Key insight:** Rust prevents data races at compile time through these rules.
