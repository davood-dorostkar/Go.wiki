## for
the condition check is different from C++. in this example, the loop is executed 5 times (if you use `i < 5` it will be executed 4 times)
```go
for i := 0; i <= end; i++ {
	fmt.Println(i)
}
```
## for over array
this way you will get only the indexes:
```go
var nums = []int{1, 2, 3}
for i := range nums {
	fmt.Println(i)
}
```
to get only the values:
```go
var nums = []int{11, 22, 33}
for _, i := range nums {
	fmt.Println(i)
}
```
to get index and values:
```go
var nums = []int{11, 22, 33}
for index, value := range nums {
	fmt.Printf("%v, %v\n", index, value)
}
```
## while
there is no while in go, but you can imitate it:
```go
i := 0
for i <= 6 {
	fmt.Println(i)
	i++
}
```
## Interrupted endless loop
```go
for {
	var input int
	fmt.Scanln(&input)
	if input == -1 {
		break
	} else {
		fmt.Printf("you entered: %v\n", input)
	}
}
```