# Solution: Iterators Basics

```rust
fn main() {
    let numbers = vec![1, 2, 3, 4, 5, 6];

    let sum: i32 = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)
        .map(|&x| x * x)
        .sum();

    println!("Sum of squared evens: {}", sum);
}
```

## Explanation

**Iterator chain:**
- `.iter()` creates an iterator
- `.filter(|&&x| x % 2 == 0)` keeps even numbers
- `.map(|&x| x * x)` squares each
- `.sum()` consumes iterator and adds up

**Why `&&x` and `&x`?**
- `iter()` yields `&i32` references
- `filter` closure receives `&&i32`
- Pattern `&&x` unpacks to `i32`

**Lazy evaluation:** Iterators don't execute until consumed (by `sum`, `collect`, etc.)

**Result:** 2² + 4² + 6² = 4 + 16 + 36 = 56
