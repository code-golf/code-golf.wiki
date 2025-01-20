The [Gleam Tour](https://tour.gleam.run/everything/) is helpful.

## Imports
An easy 1b save
```
import gleam/list
import gleam/io
pub fn main(){...}

import gleam/list
pub fn main(){...}import gleam/io
```

If you're using a module enough times, it can save to use `import ... as ...` instead for a single-char alias.

If you have a function that you use a lot, then you can declare it
```
let r=int.to_string
r(5)
```


## Looping
### `range`+`map`
Sometimes can be too long
```
list.map(list.range(1,100),fn(x){...})
```

### `fold`
This method can be better than `map` under certain circumstances, be still needs the `list` import
```
list.fold(list.range(1,100),start,fn(acc,x){...;new_x})
```

### `fn`
A recursive function would work well in many scenarios because you can just avoid the `list` import altogether, this is usually the best way to loop
```
pub fn main(){f(100,100)}
fn f(a,b){io.println(...)condition&&f(a*2,b/2)}
```
You can also use `||` instead of `&&` if `!condition` ends up shorter than `condition`.


## `case`
Generally it is better to avoid `case`, but if you have to, and you know the possible values of your condition:
```
case a%20!=2{True->a _->0}
case a%20{2->0 _->a}
```


## Parsing
Parsing string to integer:
```
result.map(int.parse(str),fn(x){...})
result.unwrap(int.parse(str),0)
```

## ASCII value
To get the ASCII value of a character
```
let assert[a,..]=string.to_utf_codepoints("h")string.utf_codepoint_to_int(a)
```

## Misc tips
- `list.each` -> `list.map`
- `case a{b->0 _->1}` -> `case a{b->0a->1}`