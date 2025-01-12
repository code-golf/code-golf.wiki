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
A recursive function would work well in many scenarios because you can just avoid the `list` import altogether
```
pub fn main(){f(100,100)}
fn f(a,b){io.println(...)f(a*2,b/2)}
```

## Parsing
Parsing string to integer:
```
result.map(int.parse(str),fn(x){...})
```

## Misc tips
- `list.map` instead of `list.each`