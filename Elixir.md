# Integer Constants
The ? operator gets the unicode codepoint for a character. So, integer literals between 100 and 1114111 can be replaced by a ? followed by the character the unicode codepoint represents to save characters and sometimes bytes as well.
# Conditionals
It is always shorter to use the boolean operators `&&` and `||` instead of `if` and `else`.
# Recursive Functions
The usual way to define a recursive function is:
```
defmodule,M do: def f(x),do: x<1&&0||x+f(x-1)
```
However, by making the function a parameter to itself this can be rewritten as an anonymous function like this:
```
f=fn f,x->x<1&&0||x+f.(f,x-1)
```
Or if you use the shorter syntax for anonymous functions you can write it like this:
```
f=&2<1&&0||&2+&1.(&1,&2-1)
```
# Modules
Modules can be imported to use function names without the corresponding module name. This saves bytes with 3 or more uses of Enum, List, or String. Also, modules are symbols so in very specific circumstances this can be helpful. If you use exactly two functions from the String module, the binding `s=String` saves one byte.
# Looping
Using list comprehensions is usually shorter than mapping over a range. Also, remember all of the features comprehensions provide. You can do nested loops, bind variables, and use filters.
# Erlang
Elixir has access to all of Erlang's functions, some of which do not have equivalent functions in Elixir's standard library.
# Charlists
Use charlists over strings when appropriate. `List.duplicate` is shorter than `String.duplicate` for example. Both display the same when printed using `IO.puts`.
# Function Call Syntax
Remember all of the ways you can call functions.
```
f(&1,g(&2,&3))
```
vs.
```
f&1,&2|>g&3
```