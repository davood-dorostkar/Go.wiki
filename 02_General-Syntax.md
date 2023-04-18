## Package
the package that you are making your project on
```go
package main
```
## import
other packages that you need to add to the project
```go
import ("fmt")
```
## Function
you should keep the curly braces in the same line as the function name

**Valid:**
```go
func main() {
	fmt.Print("hello world")
}
```
**Not Valid:**
```go
func main() 
{
	fmt.Print("hello world")
}
```
## Semicolon
it is optional, unless you want to put multiple statements in a line

**Both are valid:**
```go
fmt.Print("hello world")
fmt.Print("hello world");
```