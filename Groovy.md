- [Tips For Golfing In Groovy](https://codegolf.stackexchange.com/questions/2882/tips-for-golfing-in-groovy)
## Parsing

Converting strings to integers
```
x.toInteger()
x as Integer
x as int
```

## Looping through list/string
```
for(a in args)
args.each{it}
args.any{it}
```

## Misc
- Eval - `evaluate()` (*Warning:* slow)
- Short-circuiting is allowed: `i%2||println(i)`
- Regex matching: `x.matches("...")` -> `x=~/.../`