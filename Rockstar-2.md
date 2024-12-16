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

### Pronouns

Rockstar 2 supports `i` as a pronoun, even though it's documented obscurely.

#### Handling ARGV

This is undocumented, but `i`'s initial value is `arguments`. It's shorter to assign another variable to `i` if need be than use `arguments` directly.

### Comparisons

Rockstar 2 has undocumented `<`, `>`, `<=` and `>=` operators. If you can't avoid it, use `=` or `'s` for `==`. If you *really* can't avoid it, you have to use `isnt` for `!=`, since `'snt` doesn't work.

### Printing `\`

If you just try to `say` a string with backslashes, it will most likely not work, since it actually prints the result of [.NET's `Regex.Unescape(String)`](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.unescape) on the string ([here](https://github.com/RockstarLang/rockstar/blob/ab74340ab47c3c473a31a618aef1400e0b572458/Starship/Rockstar.Engine/RockstarEnvironment.cs#L135), might be unintentional?); this means that every `\` has to be escaped within the string. The most trivial way to achieve this would be something like the following:

```
cut str with "\"
join str with "\\"
```

However, you may want to explore whether there are more clever ways to achieve this, as splitting and then joining is pretty hefty.

### One-line blocks

If a block only has one statement (even a compound one), then place it next to the compound statement, not below it (i.e. use a space instead of a newline); this will allow you to omit the newline to end the block. For `if ... else` statements, it's the `else`-block that matters, hence you can take advantage of this even if the `if`-block is a normal block.