- Every Go program uses packages which are folders of Go files that are compiled together
- All files in the same directory should have the same package name (which is the directory name)
- Programs start running in `main`
- A name is exported if it begins with a capital letter

``` go
package main

import (
	"fmt",
	"math/rand" //package name is rand
)

//can import like this
import "fmt"
import "math"

func main() {
	// whatever
	fmt.Println(math.Pi) //Pi is the exported member
}
```


# Functions
- Type comes after the variable name
- Can omit type from consecutive params of same type
- Can return any number of results
- Return values may be named (will be variables defined at the top of the function)
``` go
func add(x int, y int) int {
	return x + y
}

func add(x, y int) int {
	return x + y
}

func swap(x, y string)(string, string){
	return y, x
}

//"naked" return, should only be used in short functions
func split(sum int)(x, y int) {
	x = sum * 4 / 9
	y = sum - x
	return
}
```


# Variables
- Var declaration can include initializers (can omit type if so
- Can use `:=` assignment for a variable ONLY inside a function
- Can declare variables in blocks like imports
- Variables declared without explicit initial value are given their `zero` value

``` go
var i, j int = 1, 2
var c, python, java = true, false, "no"


func main(){
	k := 3
}

var (
	x bool = false
	y uint64 = 1<<64-1
	z string = "hello"
)

var i int // this is 0
var f bool // this is false
var k string // this is ""
```


# Basic Types
- `bool`
- `string`
- `int, int8, int16, int32, int64, uint, uint8, uint16, uint32, uint64, uintptr`
- `byte` (alias for `uint8`)
- `rune` (alias for `int32`)
- `float32, float64`
- Note: `int` is by default 32 or 64 bits depending on the system
- The expression `T(v)` converts the value `v` to type `T` 
- Assignment between items of different type requires explicit conversion

``` go
var i int = 42
var f float64 = float64(i)
```


# Constants
- Declared using the `const` keyword 
- Cannot be declared using the `:=` syntax
- Can be character, string, boolean, or numeric values
- Untyped constant takes the type needed by its context
``` go
const Pi = 3.14
```


# For Loop
- Go has only one looping construct: `for` and the condition must be a boolean expression
- The init and post statements are optional
- Can have a `while` statement using the `for` keyword

``` go

func main(){
	for i := 0; i < 10; i++ {}
	
	//while
	i := 0
	for i < 10 {i++}
	
	//while + break
	for {break}
	
	//range over slices
	nums := []int{1, 2, 3}
	for i, v := range nums {}
}
```


# If statements
- variables declared inside an `if` short statement are also available inside `else` blocks
``` go

func sqrt(x float64) string {
	if x < 0 {
		return sqrt(-x) + "i"
	}
	return fmt.Sprint(math.Sqrt(x))
}


func pow(x, n, lim float64) float 64 {
	// declaring var in if statement
	if v := math.Pow(x, n); v < lim {
		return v
	} else {
		fmt.Printf("%g >= %g\n", v, lim)
	}
}
```


# Switch statements
- Shorter way of writing `if-else` statements
- `break` statement is automatically provided in Go
- Cases evaluate from top to bottom, stopping when a case succeeds
- Switch without a condition is the same as `switch true`

``` go
func main(){
	switch os := runtime.GOOS; os {
	case "darwin":
		fmt.Println("macOs.)
	case "linux":
		fmt.Println("Linux.)
	default:
		fmt.Printf("%s. \n", os)	
	}
	
	
	// clean way to write long if-then-else chains
	t := time.Now()
	switch {
		case t.Hour() < 12:
			// do something
		case t.Hour() < 17:
			fmt.Println("Good afternoon")
		default:
			fmt.Println("Good evening)
	}
}
```



# Defer statements
- These are commonly used to simplify functions that perform clean-up actions
- Deferred function calls are pushed onto a stack
- Deferred calls are executed last-in first-out order after the return statement is evaluated and before the function returns
``` go
func main() {
	for i := range(10){
		defer fmt.Println(i)
	}
	fmt.Println("done")
}

// will print 9, 8, ..., 0
```


**More concrete example**
``` go
func CopyFile(dstName, srcName string) (written int64, err error) {
    src, err := os.Open(srcName)
    if err != nil {
        return
    }

    dst, err := os.Create(dstName)
    if err != nil {
        return
    }

    written, err = io.Copy(dst, src)
    dst.Close()
    src.Close()
    return
}
```
- If `os.Create` fails, function will return without closing the source file
- Can resolve this cleanly using `defer`

``` go
func CopyFile(dstName, srcName string) (written int64, err error){
	src, err := os.Open(srcName)
	if err != nil { return }
	defer src.Close()
	dst, err := os.Create(dstName)
	if err != nil { return }
	defer dst.Close()
	return io.Copy(dst, src)
}
```


- Deferred functions' arguments are evaluated when defer statement is evaluated
- Deferred functions may read and assign to returning function's named return values
``` go
func c() (i int) {
	defer func() { i++ }()
	return 1 
}

// since i is the named return, it initializes i := 1
```

- use `defer` when you acquire a resource and need to guarantee cleanup


# Panic and Recover

**Panic**
- built-in function that stops the ordinary flow of control
- F calls panic, execution of F stops, deferred functions in F are executed, F returns to caller

**Recover**
- buil-in function that regains control of a panicking goroutine
- only useful inside deferred functions



# Pointers
- a pointer holds memory address of a value
- `*T` is a pointer to a `T` value and its zero value in `nil`
- The `&` operator generates a pointer to its operand
- The `*` operator denotes the pointer's underlying value (dereferencing)
- Go has no pointer arithmetic

``` go
func main() {
	i, j := 42, 2701
	p := &i //pointer to i
	fmt.Println(*p)
	*p = 21 // set i's value
}
```


# Structs
- a collection of fields where fields are accessed using dot notation
- struct fields can be accessed through a struct pointer
- struct literal denotes a newly allocated struct value by listing fields (unspecified fields become zero values)

``` go
type Vertex struct {
	X int
	Y int
}

func main(){
	v := Vertex{1, 2}
	v.X = 4
	fmt.Println(v.X)
	
	// pointer access
	p := &v
	p.X = 1e9
	
	//named literals
	v2 = Vertex{
		X: 1, Y: 2
	}
	
	//zero literals
	v3 = Vertex{}
}
```


# Slices
- in contrast to arrays, slices are dynamically-sized, flexible view into the elements of an array
- `[]T` is a slice with elements of type `T`
- slice is formed by specifying low + high bounds (excludes the last element)
``` go
func main() {
	primes := [6]int{1, 2, 3, 4, 5, 6}
	var s []int = primes[1:4] //excludes index 4
}
```

- changing elements of a slice modifies the underlying array
- other slices of the same array will see those changed
``` go
func main() {
	nums := [4]int{1, 2, 3, 4}
	a := nums[0:2]
	b := nums[2, 4]
	
	a[0] = 10 //nums and b both get changed	
}
```

**Slice Literals**
- slice literal is like an array literal without the length
```go
[3]bool{true, true, false} //array literal
[]bool{true, true, false} //slice literals
```
- when using slice literals, go creates an underlying array for the slice
- when appending to slices, go will either append to array if there is space or reallocate a new array and copy elements over
- a slice ONLY shares its backing array until it exceeds capacity


**Core Rule of Go memory**
- Use slices for almost everything. Avoid arrays in app code
- Avoid excessive allocations. Preallocate if you know the size
``` go
s := make([]int, 0, 100) //length, capacity
```


- slice has both `length (len(s))` and `capacity (cap(s))`
- `zero` value of a slice is `nil` (length, capacity = 0 with no underlying array)
- Example of slice of slices: `board := [][]string{}`



# Range
- `range` form of the loop iterates over a slice or map
- when ranging over a slice, index + element at that index are returned in the iteration

```go
var pow = []int{1, 2, 4, 8, 16, 32}

func main() {
	for i, v := range pow {
		//i is the index, v is the elem at i (copy)
	}
}
```

# Maps
- maps keys to values
- zero value of a map is `nil`
- `make` function returns a map of the given type
- can use map literals to initialize

```go
type Vertex struct {
	Lat, Long float64
}

var m map[string]Vertex

func main(){
	m = make(map[string]Vertex)
	m["Bell Labs"] = Vertex{1, 2}
}
```


**Common Commands**
- `m[key] = elem` for assignment
- `elem = m[key]` for retrieval
- `delete(m, key)` for deleting
- `elem, ok = m[key]` for testing whether a key is present (if key is not in the map, `elem` is the zero-value of the type and `ok` is false)


# Function Closures
- closure is a function value that references variables from outside the body
- function may access and assign to the referenced variables
```go
func adder() func(int) int {
	sum := 0
	return func(x int) int {
		sum += x
		return sum
	}
}
```


# Methods
- Go doesn't have classes but can define methods on types
- methods are functions with a special receiver argument
- receiver arg appears between the `func` keyword and the method name
- can declare methods on non-struct types as well (has to be in the same package)
``` go
type Vertex struct {
	X, Y float 64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.x + v.Y*v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(v.Abs())
}
```

- Can also declare methods with pointer receivers (more common since methods often modify their receiver)
- with a value receiver, the method operates on a copy instead of the original value
- therefore for methods to modify their receivers, it has to be a pointer receiver
``` go
func (v *Vertex) Scale(f float64){
	v.X = v.X * f
	v.Y = v.Y * f
}
```
- Go does automatic address-taking or dereferencing for method calls

Note
- pointer receivers are used so that the method can modify and to avoid copying large structs
- all methods on a given type should have either value or pointer receivers, not both


# Interfaces
- `interface type` is defined as a set of method signatures
- value of interface type can hold any value that implements those methods (no explicit "implements interface" declaration)

``` go
type Abser interface {
	Abs() float64
}

func main() {
	var a Abser
	v := Vertex{3, 4}
	
	a = &v // A *Vertex implements Abser because it has the Abs() method
}
```

- interface stores the 
- if concrete value inside the interface is nil, method will be called with a nil receiver (although the interface itself will not be nil)
- a nil interface holds neither value nor concrete type

**Real Use-Case of interfaces**
``` go
type Storage interface {
	Save(data []byte)
}
```
- now can swap FileStorage, S3Storage, MemoryStorage without changing code


# Type Assertions
- provides access to an interface value's underlying concrete value
- `t := i.(T)` asserts that interface value `i` holds concrete type `T` and assigns the underlying `T` value to the variable `t`
- can do a switch statement on type by doing `switch v := i.(type)`


# Stringers
- `fmt` package defines `Stringer` interface (which is like self.dunder reper)
- This interface is used to print values and every type that implements it should implement the method `Speak()`


# Errors
- error states are expressed using `error` values
- `error` type is a built-in interface which has a `Error()` method
- functions should return an error value, callers should handle errors by testing `if err != nil`

``` go
type MyError struct {
	When time.Time
	What string
}

// method
func(e *MyError) Error() string {
	return fmt.Sprintf("at %v, %s",e.When, e.What)
}

func run() error{
	return &MyError{
		time.Now(),
		"it didn't work"
	}
}
```


# Readers
- `io.Reader` is an interface for 'something that can produce bytes'
- `Read(p []byte) (n int, err error)` is the method which means fill this byte slice with data, and return number of bytes + error
- the `Read` methods populates a byte slice with data and returns the number of bytes populated and an error
``` go
func main(){
	r := strings.NewReader("Hello, Reader!)
	b := make([]byte, 8)
	for {
		n, err := r.Read(b)
		 //print functions
		 if err == io.EOF {
			 break
		 }
	}
```

- a common pattern is an `io.Reader` that wraps another `io.Reader`, modifying the stream in some way


# Images
``` go
type Image interface {
	ColorModel() color.Model //defines what colour model to use
	Bounds() image.Rectangle //creates image.Rect(0, 0, w, h)
	At(x, y int) color.Color //returns pixel colour at x, y
}
```


# Generics

- go functions can be written to work on multiple types using type params
``` go
func Index[T comparable](s []T, x T) int
```
- `comparable` is a constraint that makes it possible to use `==, !=` operators

- go also supports generic types
``` go
type List[T any] struct {
	next *List[T]
	val T
}
```



# Address Space
- set of memory addresses that can be used by a program


# Goroutines
- a `goroutine` is a lightweight thread managed by the runtime
- `go f(x, y, z)` starts a new `goroutine` which runs `f(x, y, z)` while evaluation of `f` happens in the current goroutine
- they run in the same address space so access to shared memory must be synchronized


**Channels**
- a typed conduit through which you can send and receive values with the channel operator `<-`
- sends and receives are blocking which allows for goroutines to synchronize without explicity locks
- channels can be `bufferred` 
``` go
ch <- v
v := <-ch

//channels must be created before use
ch := make(chan int)

func main(){
	s := []int{7, 2, 8, -9, 4, 0}
	c := make(chan int)
	go sum(s[:len(s)/2], c)
	go sum(s[len(s)/2:], c)
	x, y := <-c, <-c // receive from c (order not guaranteed)
}


//buffered channel with length 100
ch := make(chan int, 100) 
```

**Range and Close**
- a sender can `close` a channel to indicate no more values
- `receivers` can test whether a channel is closed using a second param
``` go
v, ok := <-ch //ok is false when the channel is closed

//can loop over values in a channel
for i := range c {}
```
- sending on a closed channel will cause a panic

``` go

// a concurrent producer-consumer pipeline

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


**Select**
- `select` statement blocks until one case can run
- chooses cases at random if multiple are ready

``` go
func fibonacci(c, quit chan int) {
	x, y := 0, 1
	for {
		select {
		case c <- x: //can i put x in channel c
			x, y = y, x+y
		case <-quit: //did quit receive a value
			fmt.Println("quit")
			return
		}
	}
}

func main() {
	c := make(chan int)
	quit := make(chan int)
	go func() {
		for i := 0; i < 10; i++ {
			fmt.Println(<-c) //keeps printing data from c as soon as it receives
		}
		quit <- 0
	}()
	fibonacci(c, quit)
}

```


# sync.Mutex
- if we don't want communication between goroutines, we need to use a mutex
- `sync.Mutex` provides two methods: `Lock` and `Unlock`
- can use `defer` to ensure the mutex is unlocked

``` go
type SafeCounter struct {
	mu sync.Mutex
	v  map[string]int
}

func (c *SafeCounter) Inc(key string) {
	defer c.mu.Unlock()
	c.mu.Lock()
	c.v[key]++
}

func main() {
	c := SafeCounter{v: make(map[string]int)}
	for i := 0; i < 1000; i++ {
		go c.Inc("somekey")
	}

	time.Sleep(time.Second)
	fmt.Println(c.Value("somekey"))
}
```