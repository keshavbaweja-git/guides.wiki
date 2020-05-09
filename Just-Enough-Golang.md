#### Declare a slice
```
var results []string
```

#### Append to a slice
```
results = append(results, result)
```

#### Append one slice to another
```
a := []int{1, 2}
b := []int{11, 22}
a = append(a, b...) // a == [1 2 11 22]
```

#### Split a string by space
```
words := strings.Fields(str)
```

#### Split a string by comma
```
words := strings.Split(str, ",")
```

#### Convert string to integer 
```
i, err := strconv.Atoi("34")
```

#### Trim whitespace from a string 
```
result := strings.TrimSpace(s)
```
### goroutines
- Unit of concurrency in go program
- Not OS Thread
- Not Green Thread - Thread managed by language runtime
- Coroutines - concurrent subroutines that are nonpreemptive (i.e. can't be interrupted)
- Go runtime observers runtime behavior of goroutines and automatically suspends them when they block and then resumes them when they are unblocked
- goroutines are implicitly concurrent constructs, with parallelism provided by Go runtime
- Go runtime schedules goroutines onto a M:N scheduler, which provides M Green threads mapped to N OS threads
- Go follows a fork-join model of concurrency
#### Simple go routines
```
func main(){
 go sayHello()
}

func sayHello(){
 fmt.Println("Hello")
}
```
```
go func(){
 fmt.Println("Hello")
}()
```
#### go routines with join point implemented by Wait Group
```
var wg sync.WaitGroup
sayHello := func(){
 defer wg.Done()
 fmt.Println("Hello")
}
wg.Add(1)
go sayHello()
wg.Wait()
```
#### go routines "Close" around the lexical scope they are declared in, thus capturing variables
```
### World is printed out
var wg WaitGroup
greeting := "Hello"
sayHello := func(){
 defer wg.Done()
 greeting = "World"
}
wg.Add(1)
go sayHello()
wg.Wait()
fmt.Println(greeting)
```