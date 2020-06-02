## Fundamentals

```kotlin
fun main(args: Array<String>) {
    println("Hello, World!")
}
```

### Variables
```kotlin
// read-only
val a: Int = 1  // immediate assignment
val b = 2   // `Int` type is inferred
val c: Int  // Type required when no initializer is provided
c = 3       // deferred assignment

// mutable
var x = 5 // `Int` type is inferred
x += 1
```

### Functions
```kotlin
fun sum(a: Int, b: Int): Int {
    return a + b
}
// or
fun sum(a: Int, b: Int) = a + b

fun printSum(a: Int, b: Int)/*: Unit*/ {
    println("sum of $a and $b is ${a + b}")
}
```

### Imports
```kotlin
import org.example.Message // Message is now accessible without qualification
// or
import org.example.* // everything in 'org.example' becomes accessible
// or
import org.test.Message as testMessage // testMessage stands for 'org.test.Message'
```

#### Default Imports
- `kotlin.*`
- `kotlin.annotation.*`
- `kotlin.collections.*`
- `kotlin.comparisons.*`
- `kotlin.io.*`
- `kotlin.ranges.*`
- `kotlin.sequences.*`
- `kotlin.text.*`
- `java.lang.*` (JVM)
- `kotlin.jvm.*` (JVM)
- `kotlin.js.*` (JS)

### Data Types

#### Automatic Casts
If an immutable local variable or property is checked for a specific type, there's no need to cast it explicitly:
```kotlin
if (obj is String) {
    // `obj` is automatically cast to `String` in this branch
    return obj.length
}
// or even
// `obj` is automatically cast to `String` on the right-hand side of `&&`
if (obj is String && obj.length > 0) {
    return obj.length
}
```

#### Strings

##### String templates
```kotlin
var a = 1
// simple name in template:
val s1 = "a is $a" 

a = 2
// arbitrary expression in template:
val s2 = "${s1.replace("is", "was")}, but now is $a"
```

### Nulls
A reference must be explicitly marked as nullable when `null` value is possible:
```kotlin
fun parseInt(str: String): Int? {
    return null
}
```
Nullable values are automatically cast to non-nullable after null check:
```kotlin
val x = parseInt(arg1)
val y = parseInt(arg2)

// println(x * y) // Compilation Error
if (x != null && y != null) {
    println(x * y)  // ok here
}
```

### Conditionals
```kotlin
fun maxOf(a: Int, b: Int): Int {
    if (a > b) {
        return a
    } else {
        return b
    }
}
// or
fun maxOf(a: Int, b: Int) = if (a > b) a else b
```
#### When expression
```kotlin
fun describe(obj: Any): String =
    when (obj) {
        1          -> "One"
        "Hello"    -> "Greeting"
        is Long    -> "Long"
        !is String -> "Not a string"
        else       -> "Unknown"
    }
```

#### Ranges
Check if a number is within a range using in operator:
```kotlin
val x = 10
val y = 9
if (x in 1..y+1) {
    println("fits in range")
}
```

### For Loop
```kotlin
val items = listOf("apple", "banana", "kiwifruit")
for (item in items) {
    println(item)
}
// or
val items = listOf("apple", "banana", "kiwifruit")
for (index in items.indices) {
    println("item at $index is ${items[index]}")
}
```
```kotlin
for (x in 1..5) {
    print(x)
}
for (x in 1..10 step 2) {
    print(x)
}
println()
for (x in 9 downTo 0 step 3) {
    print(x)
}
```

### While Loop
```kotlin
val items = listOf("apple", "banana", "kiwifruit")
var index = 0
while (index < items.size) {
    println("item at $index is ${items[index]}")
    index++
}
```

### Exceptions
Only unchecked exceptions exist in Kotlin.

## References
