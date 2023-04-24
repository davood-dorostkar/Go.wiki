## void function
```go
func say(message string) {
	fmt.Println(message)
}

say("hello")
```
## function with return
```go
func makeMessage(name string) string {
	message := "hello, " + name
	return message
}

message  := makeMessage("david")
fmt.Println(message)
```
## multiple return
```go
func calc(a int, b int) (x float32, y int) {
	x = float32(a) / float32(b)
	y = a * b
	return x, y
}

fmt.Println(calc(11, 34))
```