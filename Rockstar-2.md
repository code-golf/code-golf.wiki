### Printing

- Rockstar 2 introduced `print`, but you can still use `say` to save two bytes.
- Both `print` or `say` append a newline to the output. Rockstar 2 introduced `write`, which is functionally equivalent, but doesn't append a newline to the output by default.

### Assignment

Unlike Rockstar 1, you can do `x=y` instead of `x = y`.

#### Augmented assignment

In Rockstar 2, `var'sXval` (short for `var is X val`) is the equivalent of other languages' `var X= val`, where `X` is in `+-*/`. While this often doesn't save a byte, it can still be useful, since you can't group expressions with `()` and, in general, it can save over using an auxiliary variable.

### Omitting newlines

You can omit the newline or punctuation (in `;.!?`) between two statements outside blocks (i.e. at the top level), and all newlines and punctuation at the end of your program.

### Pronouns

Rockstar 2 supports `i` as a pronoun, even though it's documented obscurely.

#### Handling ARGV

This is undocumented, but `i`'s initial value is `arguments`. It's shorter to assign another variable to `i` if need be than use `arguments` directly.

### Comparisons

Rockstar 2 has undocumented `<`, `>`, `<=` and `>=` operators, as well as `= ` (`=` + space, `==` in other languages) and `!= ` (also with a space).

### Printing `\`

If you just try to `say` or `write` a string with backslashes, it will most likely not work, since it actually prints the result of [.NET's `Regex.Unescape(String)`](https://learn.microsoft.com/en-us/dotnet/api/system.text.regularexpressions.regex.unescape) on the string ([here](https://github.com/RockstarLang/rockstar/blob/ab74340ab47c3c473a31a618aef1400e0b572458/Starship/Rockstar.Engine/RockstarEnvironment.cs#L135), might be unintentional?); this means that every `\` has to be escaped within the string. The most trivial way to achieve this would be something like the following:

```
cut str with "\"
join str with "\\"
```

However, you may want to explore whether there are more clever ways to achieve this, as splitting and then joining is pretty hefty (here it's 29 bytes of overhead).

### One-line blocks

If a block only has one statement (even a compound one), then place it next to the compound statement, not below it (i.e. use a space instead of a newline); this will allow you to omit the newline to end the block. For `if` statements with an `else` clause, it's the `else` block that matters, hence you can take advantage of this even if the `if` block is a normal block.

This also works for nested blocks, for example `for val in arr if val say val`, omitting two newlines at the end.

### Precedence of `,`

The `,` separator (to form expression lists) can sometimes be used to override precedence and create statements that otherwise wouldn't be possible without intermediate variables. For example, consider
```rock x "Bar"
say "Foo"+x at 0+"Baz"
```
vs
```rock x "Bar"
say "Foo"+x at 0,"Baz"
```
The first example tries to query `x` for key `"0Baz"`, since `+` has higher precedence than `at`. The second one doesn't, because `at` doesn't accept expression lists, hence its operand is just `0`, with the `,` belonging to the outside expression.

### Integer Division

You may be able to save a byte on floor division by using a loop (at the cost of probably a lot of speed).
```
x=50.y=7.z=x/y.turn down z.say z.
x=50.y=7.for z in 1+x/y 0.say z.
```

### Rounding

Apart from using the built-in `turn up`, you can round a positive number up by multiplying it with a string and then dividing it by the same string:
```
x=3.1
x=x*"."/"."
say x
```
For negative numbers, this will turn the number positive and round it up.

### Built-ins

There's not a lot of built-ins, but acquaint yourself *really well* with the few there are. These include operators, mutations, `at`, `rock`/`push` (push value at end), `pop` (pop last element, mis-documented) and `roll` (pop first element). Consider *all* types of arguments to these as well. Some very nifty tricks arise from their clever usage. Some of them are listed here.

* To get the length of a string, split it into an array with `cut`, and let the array evaluate to its length.
  * Alternatively, you can get the length of a string using `str*"."/"."` (using a single character guaranteed not to be in the string for `"."`)
  * If the string is guaranteed not to have length 1, `cast` can also be used to get the codepoints of its characters instead, should they prove helpful.
* Since Rockstar doesn't have a (concise) integer division built in, it can be useful to check whether a number is an int. This can be done by checking if its string representation contains a `.`, using `number/"."`.
* If your program's arguments can be considered as tuples joined with a delimiter, after you `cut` each argument, use `pop`, `roll` and `at` on the resulting array to read them into variables. You can try to make the remaining array be useful in some form (or even get an empty array) by combining these carefully.
* If you have to pick an arbitrary delimiter, and you don't have a variable assigned to a good string, try to use a 1-digit number, as you won't need to wrap it in `""` within `join` and `cut` statements. In some cases, a 2-digit number, `ok` or `no` could also be better than a string literal.