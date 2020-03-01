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


