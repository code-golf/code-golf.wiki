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