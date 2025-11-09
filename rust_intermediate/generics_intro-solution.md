# Solution: Generics Introduction

```rust
fn largest<T: PartialOrd + Copy>(list: &[T]) -> T {
    let mut largest = list[0];
    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn main() {
    let numbers = vec![34, 50, 25, 100, 65];
    println!("Largest number: {}", largest(&numbers));

    let chars = vec!['y', 'm', 'a', 'q'];
    println!("Largest char: {}", largest(&chars));
}
```

## Explanation

**Generic syntax:**
- `<T>` declares a type parameter
- `T: PartialOrd + Copy` are trait bounds
- Function works for any type satisfying these bounds

**Trait bounds:**
- `PartialOrd` allows comparison with `>`
- `Copy` allows copying values

**Monomorphization:** Rust generates specific versions for each type at compile time (zero-cost abstraction).
