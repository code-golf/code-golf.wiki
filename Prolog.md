[Tips for golfing in Prolog](https://codegolf.stackexchange.com/questions/67023/tips-for-golfing-in-prolog) on codegolf.stackexchange.com

### Handling arguments

Use `feature(argv,A)` instead of `prolog_flag(argv,A)`.

`'$argv'(A)` is also useful but it has extra arguments at the beginning.

### Iterating over an array

Instead of using `maplist` over an array, you can use `member` with careful backtracking:

```prolog
member(V,A),code,0=1.
maplist(+,A). +A:-code.
```

### Printing

`format` can accept an arithmetic expression for numeric conversions.

```prolog
:-X is 1+2,write(X).
:-format('~d',1+2).
```

```prolog
:-X is 1+2,writeln(X).
:-format('~d
',1+2).
````

### Failing

```prolog
:-member(X,[2,3]),write(X),0=1.
:-member(X,[2,3]),\+write(X).
```