## Syntax

### Defer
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

### Method
**Method** is just a function with a receiver argument defined on types.
```go
type Vertex struct {
    X, Y float64
}
func (v Vertex) Abs() float64 {
    return math.Sqrt(v.X*v.X + v.Y*v.Y)
}
func main() {
    v := Vertex{3, 4}
    fmt.Println(v.Abs())
}
```
```go
type MyFloat float64

func (f MyFloat) Abs() float64 {
    if f < 0 {
        return float64(-f)
    }
    return float64(f)
}
func main() {
    f := MyFloat(-math.Sqrt2)
    fmt.Println(f.Abs())
}
```
Methods which need to modify their receiver are using pointer receivers:
```go
func (v *Vertex) Scale(f float64) {
    v.X = v.X * f
    v.Y = v.Y * f
}
```
- More efficient as it doesn't copy the value on each method call. 

### Channels
**Channels** are a typed conduit through which you can send and receive values with the channel operator `<-`.
```go
ch <- v    // Send v to channel ch.
v := <-ch  // Receive from ch, and assign value to v.
```
- The data flows in the direction of the arrow.
- Channels must be created before use: `ch := make(chan int)`
- By default, sends and receives block until the other side is ready.
```go
func sum(s []int, c chan int) {
    sum := 0
    for _, v := range s {
        sum += v
    }
    c <- sum // send sum to c
}
func main() {
    s := []int{7, 2, 8, -9, 4, 0}

    c := make(chan int)
    go sum(s[:len(s)/2], c)
    go sum(s[len(s)/2:], c)
    x, y := <-c, <-c // receive from c

    fmt.Println(x, y, x+y)  // -5 17 12
}
```
Channels can be _buffered_. Provide the buffer length: `ch := make(chan int, 100)`
- Sends to a buffered channel block only when the buffer is full. 
- Receives block when the buffer is empty.

Sender can _close_ the channel to indicate that no more values will be sent.
- Receivers can test whether a channel has been closed by assigning a second parameter `v, ok := <-ch`
- The loop for i := range c receives values from the channel repeatedly until it is closed.
```go
func fibonacci(n int, c chan int) {
    x, y := 0, 1
    for i := 0; i < n; i++ {
        c <- x
        x, y = y, x+y
    }
    close(c)
}
func main() {
    c := make(chan int, 10)
    go fibonacci(cap(c), c)
    for i := range c {
        fmt.Println(i)
    }
}
```