- [Tips for Golfing in Erlang](https://codegolf.stackexchange.com/questions/79955/tips-for-golfing-in-erlang)
### Output
Erlang lacks a function that "just prints" a value, with or without a trailing `\n`. Instead, you have to pick (and possibly combine) cleverly. Also consider whether the text you want to print is the "standard syntax" of a [number](https://www.erlang.org/doc/apps/erts/erlang.html#display/1) or [atom](https://www.erlang.org/doc/apps/erts/erlang.html#display/1).
* [`erlang:display/1`](https://www.erlang.org/doc/apps/erts/erlang.html#display/1): This prints a trailing `\n`, and `erlang:display(X)` is shorter than `io:write(X),io:nl()` (and it attempts to find strings in `X`).
* [`io:format/1`](https://www.erlang.org/doc/apps/stdlib/io.html#format/1)/[`io:fwrite/1`](https://www.erlang.org/doc/apps/stdlib/io.html#fwrite/1): Prefer this over `io:put_chars/1` if possible due to its shorter name.
* [`io:format/2`](https://www.erlang.org/doc/apps/stdlib/io.html#format/2)/[`io:fwrite/2`](https://www.erlang.org/doc/apps/stdlib/io.html#fwrite/2): [Formatted output](https://www.erlang.org/doc/apps/stdlib/io.html#fwrite/3).
* [`io:nl/0`](https://www.erlang.org/doc/apps/stdlib/io.html#nl/0)
* [`io:put_chars/1`](https://www.erlang.org/doc/apps/stdlib/io.html#put_chars/1): It could be shorter to replace `~`s with `~~`s and opt for `io:format/1` instead.
* [`io:write/1`](https://www.erlang.org/doc/apps/stdlib/io.html#write/1): Doesn't attempt to find strings.