## Looping
You can use `map` for looping:
```kotlin
(1..100).map{a->...a}
```
you can use `it` as well:
```kotlin
(1..100).map{...it}
```

If you want to loop a certain amount of times, use `repeat`
```kotlin
repeat(20){println("hi")}
```