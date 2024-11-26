```rust
fn main() {
    println!("Hello, world!");
}
```

## Cargo
```sh
cargo --version
cargo new hello
cargo check
cargo run
cargo build
cargo build --release
cargo update
```

## I/O
```rust
use std::io;
...
let mut input = String::new();
io::stdin()
  .read_line(&mut input)
  .expect("Failed to read line");

let parsed_num: u32 = match input.trim().parse() {
  Ok(num) => num,
  Err(_) => 0,
};
```

```rust
let x = 5;
let y = 10;
println!("x = {x} and y + 2 = {}", y + 2);
```

## Data Types

### Integers
| Length | Signed | Unsigned |
| ------ | ------ | -------- |
| 8-bit  | i8     | u8 |
| 16-bit | i16    | u16 |
| 32-bit | i32    | u32 |
| 64-bit | i64    | u64 |
| 128-bit | i128  | u128 |
| arch   | isize  | usize |

### Floating Point
| Length | Signed |
| ------ | ------ |
| 32-bit | f32    |
| 64-bit | f64    |

### Boolean
```rust
let t = true;
let f: bool = false;
```

### Characters
```
let c = 'z';
let z: char = 'ℤ';
let heart_eyed_cat = '😻';
```

### Tuples
```rust
let tup: (i32, f64, u8) = (500, 6.4, 1);
let (x, y, z) = tup;
let five_hundred = tup.0;
```

### Arrays
```rust
let a = [1, 2, 3, 4, 5];
let a: [i32; 5] = [1, 2, 3, 4, 5];
let a = [3; 5]; // [3, 3, 3, 3, 3]

let first = a[0];
let second = a[1];
```

## Variables

### Mutable variables
```rust
let mut x = 5;
x = 6;
```

### Constants
```rust
const PI_VALUE: f32 = 3.14;
```

### Shadowing
```rust
let x = 5;
let x = x + 1;
{
  let x = x * 2;
   println!("x in the inner scope is: {x}"); // 12
}
println!("x is: {x}"); // 6
```

## Functions

```rust 
fn main() {
  let five = my_function(5);
}
fn my_function(x: i32) -> i32 {
  println!("The value of x is: {x}");
  x
}
```

## Conditionals

```rust
let number = 6;

if number % 4 == 0 {
  println!("number is divisible by 4");
} else if number % 3 == 0 {
  println!("number is divisible by 3");
} else if number % 2 == 0 {
  println!("number is divisible by 2");
} else {
  println!("number is not divisible by 4, 3, or 2");
}
```

```rust
let condition = true;
let number = if condition { 5 } else { 6 };
```


## Loops
```rust
loop {
  ...
  continue;
  ...
  break;
}
```

```rust
let mut counter = 0;

let result = loop {
  counter += 1;
  if counter == 10 {
    break counter * 2;
  }
};
```

### Labels

```rust
'first_loop: loop {
  ...
  loop {
    if ... {
      break;
    }
    else {
      break 'first_loop;
    }
  }
}
```

### While
```rust
while number > 0 {
  number -= 1;
}
```

### For
```rust
let a = [10, 20, 30, 40, 50];

for element in a {
  println!("the value is: {element}");
}
```
```rust
for number in (1..4).rev() {
  println!("{number}!"); // 3! 2! 1!
}
```