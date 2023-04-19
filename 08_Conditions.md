## if Statement
note: you cannot put the else's to the next line
```go
if in < 20 {
	fmt.Print("low value")
} else if in > 30 {
	fmt.Print("hight value")
} else {
	fmt.Print("mid value")
}
```
## Logicals
```go
&& // and
|| // or
```
## Switch
```go
switch input {
case 1:
	fmt.Println("low value")
case 2:
	fmt.Println("mid value")
default:
	fmt.Println("high value")
}
```