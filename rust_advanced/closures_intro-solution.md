# Solution: Closures Introduction

```rust
fn apply_operation<F>(vec: &Vec<i32>, op: F) -> Vec<i32>
where
    F: Fn(i32) -> i32,
{
    vec.iter().map(|&x| op(x)).collect()
}

fn main() {
    let numbers = vec![1, 2, 3, 4];

    let squared = apply_operation(&numbers, |x| x * x);
    println!("Squared: {:?}", squared);

    let doubled = apply_operation(&numbers, |x| x * 2);
    println!("Doubled: {:?}", doubled);
}
```

**Explanation**

Closures are anonymous functions that can access variables from their environment.  
Rust can usually infer parameter and return types automatically.

Here, `apply_operation` takes a closure (`op`) and applies it to every element using `map`.  
`collect()` turns the iterator back into a `Vec<i32>`.

**The `Fn` traits**
- `Fn` — borrows values immutably
- `FnMut` — borrows values mutably
- `FnOnce` — takes ownership

We use `Fn` here because the closures don’t modify or consume any variables.