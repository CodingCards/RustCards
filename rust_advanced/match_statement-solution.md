# Solution: Pattern Matching with Match

```rust
fn main() {
    println!("{}", describe_number(0));    // "zero"
    println!("{}", describe_number(2));    // "small"
    println!("{}", describe_number(7));    // "medium"
    println!("{}", describe_number(42));   // "large"
}

fn describe_number(n: i32) -> &'static str {
    match n {
        0 => "zero",
        1..=3 => "small",
        4..=10 => "medium",
        _ => "large",
    }
}
```

## How It Works

1. **`match n`**: Matches against the value of `n`
2. **`0 =>`**: Single value pattern
3. **`1..=3 =>`**: Inclusive range pattern (1, 2, and 3)
4. **`4..=10 =>`**: Another inclusive range
5. **`_ =>`**: Catch-all pattern (matches anything else)

## Why Match is Powerful

**Exhaustiveness**: The compiler checks that all possible values are handled:

```rust
// This won't compile - missing the _ case:
fn broken(n: i32) -> &'static str {
    match n {
        0 => "zero",
        1..=3 => "small",
        // ❌ Error: non-exhaustive patterns
    }
}
```

**Pattern Destructuring**: Match can extract values from enums and structs:

```rust
enum Status {
    Ok(i32),
    Error(String),
}

match status {
    Status::Ok(code) => println!("Success: {}", code),
    Status::Error(msg) => println!("Error: {}", msg),
}
```

## Match vs If-Let

For single patterns, use `if let` for brevity:

```rust
// Match (verbose for one case)
match some_option {
    Some(x) => println!("{}", x),
    None => {},
}

// If-let (cleaner)
if let Some(x) = some_option {
    println!("{}", x);
}
```

## Key Takeaway

`match` is exhaustive pattern matching - the compiler ensures you handle all cases. Use ranges (`..=`), catch-all (`_`), and guards (`if condition`) for complex patterns.
