# Pattern matching with `match`

Write a function that classifies a number as "zero", "small" (1–3), "medium" (4–10) or "large" (anything else) using `match`.

```rust
fn main() {
    println!("{}", describe_number(0));    // Should print "zero"
    println!("{}", describe_number(2));    // Should print "small"
    println!("{}", describe_number(7));    // Should print "medium"
    println!("{}", describe_number(42));   // Should print "large"
}

// TODO: Implement using match
fn describe_number(n: i32) -> &'static str {
    // Your code here
}
```
 
