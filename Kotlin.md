- [Tips for golfing in Kotlin](https://codegolf.stackexchange.com/questions/126464/tips-for-golfing-in-kotlin)
## Looping
You can use `map` for looping:
```kotlin
(1..100).map{a->...a}
```
you can use `it` as well:
```kotlin
(1..100).map{...it}
```
To loop through args, you can use 
```kotlin
args.map{...it}""
``` 
```kotlin
args.map{a->...a}""
```
However, you have to add double quotes at the end to avoid implicit output. ```""```

If you want to loop a certain amount of times, use `repeat`
```kotlin
repeat(20){println("hi")}
```

## String interpolation
You can use `$` to interpolate values of variables into strings.
```kotlin
var s="World"
print("Hello, $s!") // Prints: Hello, World!
```
Use `${}` to interpolate expression values.
```kotlin
var x=123
var y=456
print("$x+$y-12=${x+y-12}") // Prints: 123+456-12=567
```