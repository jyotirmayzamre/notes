# Chapter 1: Tutorial

## 1.1. Hello, World
- `go run file.go` compiles source code, links with libraries and runs the exectuable
- `go build file.go` compiles and creates an executable 
- go code is organized into packages which consist of .go files in a single director
- each source file needs a `package name` declaration
- in order to import packages in one file, use `go mod init module-name`

- package `main` is special because it defines a standalone executable program
- the function main is also special because execution of the program happens here
- `go fmt ./...` rewrites code into the standard format


## 1.2. Command-Line Arguments
- `os.Args` is a variable that contains command-line arguments (slice of strings)
- first element - `os.Args[0]` is the name of the command itself
- garbage collection can be costly so avoid operations to create new objects every time

# 1.3. Finding Duplicate Lines
- print each line that appears more than once preceded by its count
- `bufio` package helps make input and output efficient
- exposes a `Scanner` type which reads input and breaks it into lines or words
- each call to the `.Scan()` method reads the next line and removes the newline character from the end (text obtained by the `.Text()` method)
- `os.Open(file)` returns a pointer to an open file and an error and `f.Close()` closes the open file
- `make` returns a reference to whatever object was created (like a map)

- streaming mode of file opening
``` go
package main

import (
"bufio"
"fmt"
"os"
)

func main() {
	counts := make(map[string]int)
	files := os.Args[1:]
	if len(files) == 0 {
		countLines(os.Stdin, counts)
	} else {
		for _, arg := range files {
			f, err := os.Open(arg)
			if err != nil {
				fmt.Fprintf(os.Stderr, "dup2: %v\n", err)
			}
			countLines(f, counts)
			f.Close()
		}
	}

	for line, n := range counts {
		if n > 1 {
			fmt.Printf("%d\t%s\n", n, line)
		}
	}
}

func countLines(f *os.File, counts map[string]int) {
	input := bufio.NewScanner(f)
	for input.Scan() {
	counts[input.Text()]++
}
```


- `os.ReadFile` can be used to read the entire file into memory, returns a byte slice and error


## 1.4. Animating a GIF
- use the `image/gif` package 

## 1.5. Fetching a URL
- go provides a collection of packages under `net` for this
- `net/http.Get()` function makes an HTTP request and returns a  pointer to the `http.Response` struct
- the `Body` field contains the server response as a readable stream
- `io.ReadAll()` reads the entire response and the body stream has to be closed 

``` go
package main

import (
	"fmt"
	"io"
	"net/http"
	"os"
)

func main() {
	for _, url := range os.Args[1:] {
		resp, err := http.Get(url)
		if err != nil {
			fmt.Fprintf(os.Stderr, "fetch: %v\n", err)
		}
		b, err := io.ReadAll(resp.Body)
		resp.Body.Close()
		if err != nil {
			fmt.Fprintf(os.Stderr, "fetch: reading %s: %v\n", url, err)
			os.Exit(1)
		}
		fmt.Printf("%s", b)
	}
}
```

- `os.Open()` is read-only, `os.Create()` returns a file that implements `io.Writer`


# 1.6. Fetching URLs Concurrently

- `ch := make(chan string)` creates a channel that can send and receive `string` values
- channels are blocking by default so send waits until someone receives and receive waits until someone sends
- `func(ch chan<- string)` passes a send only channel into the function
- `func(ch <-chan string)` passes a receive-only channel into the function



## 1.7. A Web Server
- `http.HandleFunc(p string, handler func)` connects a handler function to incoming URLs that begin with `p`
- a request is a struct of type `http.Request` and is given to the handler
- a handler takes in a `http.ResponseWriter` and a pointer to the request struct

``` go
func main() {
	http.HandleFunc("/", handler) 
	log.Fatal(http.ListenAndServe("localhost:8000", nil))
}

func handler(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "URL.Path = %q\n", r.URL.Path)
}
```

- to run a webserver, `go run file.go &`
- use `go doc function-name` to check the docs from the command line




# Chapter 2:  Program Structure

## 2.1. Names
- name begins with a letter or an underscore+ can have any number of additional letters, digits, and underscores
- entity declared within a function is local to that function
- if declared outside, it is visible to all files of the package it belongs to
- upper case starting letter means the thing is exported
- camelCase is used in go

## 2.2. Declarations
- `var, const type, func`
- each file begins with a package declaration that says what package the file is a part of
- package declaration -> import declarations -> package-level declarations

## 2.3. Variables
- `var name type = expression` or `name := expression` (type is inferred from the assignment)
- if expression is omitted, the initial value is the `zero value` 
- can declare multiple variables in one declaration: `var i, j, k int`
- `:=` is a declaration whereas `=` is an assignment
- a short variable declaration must declare at least one new variable

**Pointers**
- address of a variable - location at which a value is stored
- `&x` yields a pointer to a type(x) variable, `*x` is used to derefence the pointer
- zero value for a pointer of any type is `nil`
- `aliases` are created every time a pointer is copied

**new Function**
- `new(T)` can be used to create an unnamed variable of type T init to zero value
- it returns the address of the unnamed variable
```go
p := new(int)
*p = 2
```

**Lifetime of Variables**
- `lifetime`: interval of time during which it exists 
- package-level variables live the entire execution of the program
- local variables have dynamic lifetimes
- heap-allocation occurs when a local variable 'escapes' from its enclosing function

```go
var global *int

//x 'escapes' from f so it is heap-allocated
func f(){
	var x int
	x = 1
	global = &x
}
```

## 2.4. Assignments
- in tuple assignment, right hand expressions are evaluated before variables are updated
- map lookups, type assertions, or channel receives produce an additional boolean result if they appear in an assigment `v, ok = <- ch`
- can assign unwanted values to a blank identifier using `_`

## 2.5. Type Declarations
- type declaration defines a new `named type` that has the same underlying type as an existing type
``` go
type Celsius float64
```
- conversion from one type to another is allowed if both have the same underlying type (or if pointers pointing to same underlying type)

## 2.6. Packages and Files
- packages support modularity, encapsulation, reuse, etc
- each package serves as a separate namespace for declarations
- any variable/func/struct/etc with an uppercase letter is exported by the package

**Package Initialisation**
- begins by initialising package level variables in the order in which they are declared
- dependencies are resolved first
- `init` functions can be used to initialise and they are automatically executed

**Benchmarking**
- Write in a file ending with `_test.go`
- Use the `testing` package 


## 2.7. Scope
- scope of a declaration is a region of the program text within which the declaration has occurred



# Chapter 3: Basic Data Types


# Chapter 4: Composite Types
## 4.1. Arrays
- fixed length sequence of 0 or more elements of a type



# Chapter 8: Goroutines and Channels

## 8.1. Goroutines
- concurrently executing activity is called a `goroutine`
- assume goroutine is similar to a thread
- program's main goroutine calls the main function
- new goroutines are created by the `go` statement (method call prefixed by the `go` keyword)
- causes the function to be called in a newly created goroutine

``` go
go f() // new goroutine that calls f() without waiting
```

- when the main function returns, all goroutines are terminated and program exits

**Simple blocking server**
``` go
func main() {
	listener, err := net.Listen("tcp", "localhost:8000")
	if err != nil {
		log.Fatal(err)	
	}
	for {
		conn, err := listener.Accept()
		if err != nil {
			log.Print(err)
			continue
		}
	handleConn(conn)
	}
}

func handleConn(c net.Conn) {
	defer c.Close()
	for {
		_, err := io.WriteString(c, time.Now().Format())
		if err != nil {
			return
		}
		time.Sleep(1 * time.Second)
	}
}
```

- `net.Listen(network, address)` creates a `net.Listener` object that listens for incoming connections on a network port
- listener's `Accept` method blocks until an incoming conn request is made and returns a `net.Conn` obj (which satisfies `io.Writer` interface)
- `handleConn` writes current time to the client in a loop which only ends when the client disconnects
- `net.Dial` can be used to create a client
- add the `go` keyword to `handleConn` to handle connections concurrently


**Note**
- arguments to the function started by go are evaluated when the go statement itself is executed

## 8.4. Channels

- `channels` are the connections between goroutines
- connection mechanism that allows goroutines to communicate
- each channel has a type

``` go
ch := make(chan int)
```

- a channel is a reference type and has zero value `nil`
- channels of the same type can be compared using `==` and will be true if they reference the same channel data structure

**Principal Operations**
- channel can `send` and `receive` data or `close`
- goroutine A can execute a send statement to a goroutine B executing a receive statement
- `<-` operator is used

``` go
ch <- x //send
x = <-ch //receive
<-ch //received value is discarded
```

- attempts to send to a closed channel will panic
- attempts to receive from a closed channel will yield the value already sent, any receive operations post this will yield the zero value of the channel type

```go
close(ch)
```

- channel can be `buffered` or `unbuffered`
``` go
ch = make(chan int) //unbuffered
ch = make(chan int, 3) //buffered with capacity 3
```

### 8.4.1. Unbuffered Channels

- `send` is a blocking operation if executed without another goroutine executing `receive`
- `receive` is also a blocking operation if executed without another goroutine executing `send`

- communication over an unbuffered channel causes goroutines to synchronize
- receipt of the value happens before reawakening of sending goroutine

Example
``` go
func main() {
	conn, err := net.Dial("tcp", "localhost:8000")
	done := make(chan struct{})
	go func(){
		io.Copy(os.Stdout, conn)
		log.Println("done")
		done <- struct{}{}
	}()
	io.Copy(conn, os.Stdin)
	conn.Close()
	<-done
}
```
- messages are called events when sole purpose is synchronization


### 8.4.2. Pipelines
- channels can be used to connect goroutines - output of one can be input to another
- pipelines are found in long-running server programs for lifelong communication
- can close a channel by using the in-build `close(chan)` method
- on a closed channel, all send operations will panic and all receive operations will yield a zero value
- Can receive a value from a channel + boolean to indicate whether the receive was successful or not
```go
go func() {
	for {
		x, ok := <- naturals
		if !ok {
			break
		}
		squares <- x*x
	}
	close(squares)
}
```

- can use a range loop to iterate over channels too
```go
go func() {
	for x := range naturals {
		squares <- x * x
	}
}
```


### 8.4.3. Unidirectional Channel Types
- go type system provides unidrectional channel types that expose only send or receive operations
- prevents misuse of passed channels with different intentions
```go
func squarer(out chan<-int //send only
			, in <-chan int) //receive only
```
- conversions from bidirectional to unidirectional channel types are permitted in any assignment
- you can declare send-only and receive-only channels 

### 8.4.4. Buffered Channels
- buffered channels have a queue of elements whose max size is determined by size passed to `make`
- send  inserts element at the back of the queue, receive removes an element from the front
- if channel is full, send operation blocks its goroutine. if channel is empty, receive operation blocks its goroutine
- `cap(ch)` can be used to get buffer capacity
- `len(ch)` can be used to get the number of elems in buffer (of limited value due to staleness)
- dont use buffered channels as queue within a single goroutine, can lead to blocking

- unbuffered channels give stronger synchronization guarantees because send and receive operations are in sync
- however since unbuffered channels have no capacity to store values, a send has to synchronize otherwise goroutines will block forever

- buffering smooths out temporary differences in processing speed

## Looping in Parallel
- common concurrency patterns for executing all the interations of a loop in parallel

**Thumbnail Program**
- given a function to resize an image to a thumbnail, can execute all operations in parallel by just attaching a go keyword
```go
func makeThumbnails(filenames []string) {
	for _, f := range filenames {
		go thumbnail.ImageFile(f)
	}
}
```
- this is incorrect because `makeThumbnails` returns before finishing the work. it just starts all the goroutines
- can make inner goroutines report completion to a channel in the outer goroutine - which only needs to count num of events returned

```go
for _, f := range filenames {
	go func() {
		thumbnail.ImageFile(f)
	}()
}
```
- the above snippet is incorrect because of loop variable capture - the variable is shared by all the anonymous function values and updated in every iteration.
- by the time the goroutine starts executing, for loop may have updated `f` 

``` go
func makeThumbnails(filenames []string) error {
	errors := make(chan error)
	
	for _, f := range filenames {
		go func(f string) {
			_, err := thumbnail.ImageFile(f)
			error <- err
		}
	}
	
	for range filenames {
		if err := <- errors; err != nil {
			return err
		}
	}
	
	return nil
}
```
- the issue with this is: when the error is returned to the caller, there's no goroutine draining the errors channel. So each remaining worker goroutine will block forever (because no receiver, it is an unbuffered channel)
- 2 possible solutions - create a buffered channel or create another goroutine to drain the channel on the side

**Final version of thumbnail**
- file names are received over a channel of strings so we cannot predict the number of loop iterations
- to know when the last goroutine has finished, need a counter for before goroutine starts and when it finished
- called `sync.WaitGroup` 