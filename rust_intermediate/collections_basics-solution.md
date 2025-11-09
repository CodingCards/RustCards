# Solution: Collections Basics

```rust
use std::collections::HashMap;

fn main() {
    let text = "hello world hello rust world";
    let mut word_count = HashMap::new();

    for word in text.split_whitespace() {
        *word_count.entry(word).or_insert(0) += 1;
    }

    for (word, count) in &word_count {
        println!("{}: {}", word, count);
    }
}
```

## Explanation

**HashMap operations:**
- `HashMap::new()` creates an empty map
- `entry()` gets Entry for a key
- `or_insert(0)` inserts 0 if key doesn't exist
- Returns mutable reference to value

**Key pattern:** `*entry().or_insert(0) += 1`
- Get or create entry
- Dereference to modify value
- Increment count

**Other collections:**
- `Vec<T>` - growable array
- `HashSet<T>` - unique values
- `BTreeMap<K,V>` - sorted map
