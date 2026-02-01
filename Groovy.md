- [Tips For Golfing In Groovy](https://codegolf.stackexchange.com/questions/2882/tips-for-golfing-in-groovy)
## Parsing

Converting strings to integers
```groovy
x.toInteger()
x as Integer
x as int
```

## Looping through list/string
```groovy
for(a:args){a} // Java-style syntax; braces may be omitted if the body is only one statement
args.any{it} // Must return falsy value to keep iterating
args.min{it} // Sometimes useful for non-falsy values
args.each{it} // Most general iteration method, but rarely optimal
```

## Looping through integers
```groovy
10.times{}
for(n:0..9){} // better than .times when the variable is used at least twice and braces aren't needed
0.upto(10){}
(0..9).any{} // or any other list methods
0.step(10,2){} // loop with a step
```

## Misc
- Eval - `Eval.me()`, or `evaluate()` to have access to current scope (*Warning:* slow)
- Short-circuiting is allowed: `i%2||println(i)`
- Regex matching: `x.matches("...")` -> `x=~/.../`
- Sometimes you can save a byte by converting a string to regex and avoiding parentheses: `println~(a+b).replace(...)` vs `println((a+b).replace(...))`.
- Use spread-dot instead of `collect` to apply a method call to all elements in a collection: `x*.multiply(2)`
- Reference [DefaultGroovyMethods](https://docs.groovy-lang.org/latest/html/api/org/codehaus/groovy/runtime/DefaultGroovyMethods.html) and [StringGroovyMethods](https://docs.groovy-lang.org/latest/html/gapi/org/codehaus/groovy/runtime/StringGroovyMethods.html) for extra methods Groovy adds to common JDK classes. [EncodingGroovyMethods](https://docs.groovy-lang.org/latest/html/gapi/org/codehaus/groovy/runtime/EncodingGroovyMethods.html) is also worth a look.
- Become familiar with the Groovy [operators](https://groovy-lang.org/operators.html) and how they're overloaded for various types. Some are very useful.

# Packers

## 2:1

<details>
<summary>Spoiler</summary>

### Decompressor

```groovy
evaluate new String('...'.getBytes('UTF-16LE'))
```

If the hole has no arguments, `Eval.me` may be used instead of `evaluate` to save 1 byte.

### Compressor

```python
# python
print('CODE'.encode().decode('utf-16le'))
```
</details>