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
## Restrictions
you cannot declare and define the a variable in the same scope like:
```go
var	name string;
name = "david";
```
you cannot leave a `const` without value like:
```go
const count int;
```
you cannot declare a variable inside a function and not use it like:
```go
func main(){
	var dir int = 200;
	fmt.Println(num);
}
```