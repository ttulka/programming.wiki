**Defer** statement pushes a function call onto a list.
- A deferred function's arguments are evaluated when the defer statement is evaluated.
- Deferred function calls are executed in Last In First Out order after the surrounding function returns.
- Deferred functions may read and assign to the returning function's named return values.
```go
// returns 2
func c() (i int) {
    defer func() { i++ }()
    return 1
}
```