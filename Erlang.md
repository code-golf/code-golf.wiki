- [Tips for Golfing in Erlang](https://codegolf.stackexchange.com/questions/79955/tips-for-golfing-in-erlang)
## Output
Erlang lacks a function that "just prints" a value, with or without a trailing `\n`. Instead, you have to pick (and possibly combine) cleverly. Also consider whether the text you want to print is the "standard syntax" of a [number](https://www.erlang.org/doc/apps/erts/erlang.html#display/1) or [atom](https://www.erlang.org/doc/apps/erts/erlang.html#display/1).
* [`erlang:display/1`](https://www.erlang.org/doc/apps/erts/erlang.html#display/1): This prints a trailing `\n`, and `erlang:display(X)` is shorter than `io:write(X),io:nl()` (and it attempts to find strings in `X`).
* [`io:read/1`](https://www.erlang.org/doc/apps/stdlib/io.html#read/1): Intended for reading input, but can also display a prompt that goes to stdout. This should be used for string output when you don't need special formatting. (The docs lie--it'll accept any term, not just strings.) Don't use `io:put_chars`.
* [`io:format/2`](https://www.erlang.org/doc/apps/stdlib/io.html#format/2)/[`io:fwrite/2`](https://www.erlang.org/doc/apps/stdlib/io.html#fwrite/2): [Formatted output](https://www.erlang.org/doc/apps/stdlib/io.html#fwrite/3).
* [`io:nl/0`](https://www.erlang.org/doc/apps/stdlib/io.html#nl/0)
* [`io:write/1`](https://www.erlang.org/doc/apps/stdlib/io.html#write/1): Doesn't attempt to find strings.

## Miscellaneous

* If you need a module more than once, you can bind its atom to a shorter name: `L=lists,L:seq(1,100)`
* Specific functions can also be bound to shorter names: `L=fun lists:seq/2,L(1,100)`
* The `$` syntax can be used for integers. `$d` instead of `100` save 1 byte. But also, `$` breaks up tokens, so can be useful even if it's not shorter by itself. `N rem$drem$ ` instead of `N rem 100 rem 32`. Unicode works too for larger integers!
* Many Erlang functions that operate on "strings" actually operate on `iodata`, which is a list that may contain code points, binary, and other other `iodata`. This means that instead of concatenating together strings, you can sometimes put them in a list: `"Foo"++"Fizz"++"Buzz"++"Bar"` vs `["Foo","Fizz","Buzz","Bar"]`