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
A recursive function would work well in many scenarios because you can just avoid the `list` import altogether. Note that you could use tricks to break out of this recursion to get rid of `case`
```
pub fn main(){f(100,100)}
fn f(a,b){io.println(...)case _condition_{True->f(a*2,b/2)_->0}}
```

## Parsing
Parsing string to integer:
```
result.map(int.parse(str),fn(x){...})
```

## ACSII value
To get the ACSII value of a character
```
let assert[a,..]=string.to_utf_codepoints("h")string.utf_codepoint_to_int(a)
```

## Misc tips
- `list.each` -> `list.map`
- `case a{b->0 _->1}` -> `case a{b->0a->1}`