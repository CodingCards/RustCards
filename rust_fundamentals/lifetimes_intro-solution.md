# Solution: Lifetimes - Reference Validity

```rust
fn main() {
    let s1 = String::from("short");
    let s2 = String::from("longer string");

    let result = longest(&s1, &s2);
    println!("Longest: {}", result);  // "longer string"

    let s3 = String::from("medium");
    {
        let s4 = String::from("tiny");
        let result2 = longest(&s3, &s4);
        println!("Longest: {}", result2);  // "medium"
    }
    // result2 can't be used here - it references s4 which is dropped
}

fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

## How It Works

1. **Lifetime Parameter**: `'a` is a lifetime parameter (read as "tick a")
2. **Input Lifetimes**: Both `x` and `y` must live at least as long as `'a`
3. **Output Lifetime**: The returned reference also lives for `'a`
4. **Borrow Checker**: Ensures the returned reference is valid as long as both inputs are valid

## Why Lifetimes Are Needed

Without lifetime annotations, the compiler doesn't know which input the output is tied to:

```rust
// ❌ This won't compile - missing lifetime specifier
fn longest(x: &str, y: &str) -> &str {
    if x.len() > y.len() { x } else { y }
}
```

The compiler needs to know: "Will the returned reference outlive its source?"

## Lifetime Elision Rules

In simple cases, Rust infers lifetimes automatically:

```rust
// These two are equivalent:
fn first_word(s: &str) -> &str { ... }
fn first_word<'a>(s: &'a str) -> &'a str { ... }
```

Elision rules:
1. Each input reference gets its own lifetime
2. If there's exactly one input lifetime, it's assigned to all outputs
3. If there's `&self` or `&mut self`, its lifetime is assigned to all outputs

## Common Patterns

**Multiple Lifetimes**:
```rust
// x and y can have different lifetimes
fn announce<'a, 'b>(x: &'a str, y: &'b str) -> &'a str {
    println!("Announcement: {}", y);
    x  // Only returns reference to x
}
```

**Structs with References**:
```rust
struct Excerpt<'a> {
    text: &'a str,
}

impl<'a> Excerpt<'a> {
    fn get_text(&self) -> &'a str {
        self.text
    }
}

let novel = String::from("Call me Ishmael...");
let excerpt = Excerpt { text: &novel };
```

**Static Lifetime**:
```rust
// 'static means the reference lives for the entire program
let s: &'static str = "This is a string literal";
```

## Dangling Reference Prevention

Lifetimes prevent this bug at compile time:

```rust
fn dangle() -> &str {
    let s = String::from("hello");
    &s  // ❌ Error: s is dropped but reference returned
}

// Correct: Return owned value instead
fn no_dangle() -> String {
    let s = String::from("hello");
    s  // ✅ Ownership moved to caller
}
```

## Key Takeaway

Lifetimes are Rust's way of ensuring references are always valid. They're:
- **Generic parameters** (like `<T>`) but for reference validity
- **Compile-time checks** with zero runtime cost
- **Usually inferred** but sometimes need explicit annotations

Think: "How long does this reference need to be valid?"
