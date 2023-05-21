* [Tips for golfing in Swift](https://codegolf.stackexchange.com/questions/79203/tips-for-golfing-in-swift)

## Substrings 
### Prefix && Suffix (Thank primo)
```Swift
let str = "Hello! World"
str.prefix(6) // "Hello!"
str.suffix(5) // "World"
```
### Splitting
The split function can take a closure that tells it what characters to split on. Split on spaces using
```Swift
i.split{$0==" "}
```
## Typecasting
### String
```Swift
String(i)
```
can be
```Swift
"\(i)"
```
### Array
```Swift
Array(i)
```
can be
```
[]+i
```

## Looping
```Swift
for i in 0...100{print(i)}
(0...100).map{print($0)}
```

## Conditional printing
Usually the same length, but depending on specific situation one can be shorter than the other
```Swift
if a>0{print(a)}
a>0 ?print(a):()
```