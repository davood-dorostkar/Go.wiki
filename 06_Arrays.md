## Define
By default, when you create an array in Go, all its elements are initialized to their respective zero values. For an int type, the zero value is 0.
```go
var numbers [5]int
```
```go
var numbers = [5]int{10, 20, 30, 40, 50}
```
```go
var numbers = []int{10, 20, 30, 40, 50}
```
```go
numbers := [5]int{10, 20, 30, 40, 50}
```
## Slice
note that the end of range is non-inclusive
```go
var arr = [3]string{"a","b","c"}

arr[1] // b
arr[:2] // a , b
arr[1:2] // b
arr[1:] // b , c
``` 
