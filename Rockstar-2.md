### Printing

- Rockstar 2 introduced `print`, but you can still use `say` to save two bytes.
- Both `print` or `say` append a newline to the output. Rockstar 2 introduced `write`, which is functionally equivalent, but doesn't append a newline to the output by default.

### Initialization

Unlike Rockstar 1, you can remove all whitespace when initializing variables.

```
x=0
y=1
```
Discarding the newline saves an additional byte for initializations done at the start of your program.
```
x=0y=1
```

### Comparisons

Rockstar 2 has `<`, `>`, `<=` and `>=` operators. If you can't avoid it, use `'s` for `==`. If you *really* can't avoid it, you have to use `isnt` for `!=`, since `'snt` doesn't work.

### Printing `\`

If you just try to `say` a string with backslashes, it will most likely not work, since it actually prints the result of [.NET's `Regex.Unescape(String)`](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.unescape) on the string (this might be unintentional?); this means that every `\` has to be escaped within the string. The most trivial way to achieve this would be something like the following:

```
cut str with "\"
join str with "\\"
```

However, you may want to explore whether there are more clever ways to achieve this, as splitting and then joining is pretty hefty.