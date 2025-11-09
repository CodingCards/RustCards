# Lifetimes – reference validity

Write a function that returns the longer of two string slices. Add lifetime annotations so the compiler understands the output borrows from the inputs.

```rust
fn main() {
    let s1 = String::from("short");
    let s2 = String::from("longer string");

    let result = longest(&s1, &s2);
    println!("Longest: {}", result);  // Should print "longer string"

    // Test with different scopes
    let s3 = String::from("medium");
    {
        let s4 = String::from("tiny");
        let result2 = longest(&s3, &s4);
        println!("Longest: {}", result2);
    }
    // result2 can't be used here - why?
}

// TODO: Add lifetime annotations
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```
 
