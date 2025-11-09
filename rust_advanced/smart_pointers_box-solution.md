# Solution: Smart Pointers Box

```rust
enum List {
    Cons(i32, Box<List>),
    Nil,
}

use List::{Cons, Nil};

fn main() {
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));

    if let Cons(first, _) = list {
        println!("First element: {}", first);
    }
}
```

## Explanation

**Box<T>:**
- Heap allocation
- Single ownership
- Known size at compile time
- Enables recursive types

**Why Box for recursion?**
Without Box, compiler can't determine size:
```rust
enum List {
    Cons(i32, List), // Error: infinite size!
    Nil,
}
```

Box has fixed size (pointer), breaking recursion.

**Other smart pointers:**
- `Rc<T>` - Reference counting
- `RefCell<T>` - Interior mutability
