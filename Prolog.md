[Tips for golfing in Prolog](https://codegolf.stackexchange.com/questions/67023/tips-for-golfing-in-prolog) on codegolf.stackexchange.com

### Handling arguments

Use `feature(argv,A)` instead of `prolog_flag(argv,A)`.

`'$argv'(A)` is also useful but it has extra arguments at the beginning.

### Iterating over an array

Instead of using `maplist` over an array, you can use `member` with careful backtracking. You can also use `nth0` or `nth1` to get the index of the element as well:

```prolog
maplist(+,A). +A:-code.
member(V,A),code,0=1.
nth0(I,A,V),code,0=1.
nth1(I,A,V),code,0=1.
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

### Packing

Use backticks to get a list of character codes:
```prolog
:- `0{𞉀` = [48,123,123456].
```

Big numbers can be written using `<radix>'<number>` syntax:
```prolog
:- 36'PROLOG = 1558151872.
```

### Managing predicates

You can add fact (or rule) dynamically using `assert`:
```prolog
:-X=2,Y=3,assert(f(X,Y)),f(2,3),write('success'),f(2,5),write('unreachable').
:-X=2,Y=3,assert(X+Y),2+3,write('success').
:-X=2,assert(\X),\2,write('success').
:-X=2,Y=3,Z=4,assert(X+Y+Z),2+3+4,write('success').
```