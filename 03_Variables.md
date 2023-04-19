```go
var message string
var count int
```
```go
var message string = "Hello, world!"
var count int = 42
```
```go
var message *string
```
```go
const message = "Hello, world!"
const message string = "Hello, world!"
```
```go
var (
    name string = "John"
    age int = 30
)
const (
    address string = "123 Main St"
)
```
this one is only possible inside a function, not in the root scope:
```go
message := "Hello, world!"
count := 42
```