## General
All tips on the [Python wiki page](./python) also apply to Coconut.

Documentation for Coconut is available here [🥥](https://coconut.readthedocs.io/en/latest/DOCS.html#).

## Functions
Use implicit function application (`f x` instead of `f(x)`) when every parameter is represented by a variable or constant value, with the exception of string literals.
```coconut
print(100)
print 100

i="Coconuts"
print(42,i)
print 42 i
```

Use infix representation for functions with two parameters.
```coconut
print(42,"Coconuts")

42`print`"Coconuts"
```

Use the implicit form of the `=>` operator in anonymised lambdas with one parameter (can be accessed via `_`).
```coconut
map(x=>print(x+21),range 5)

map(=>print(_+21),range 5)
```

## Integer coefficients
When multiplying an integer literal and a variable, `*` can be omitted, such as `2x` instead of `2*x`.
```

## Arguments
There is no need to import `sys` to get the list of arguments, as it's possible to access it via an already imported module `os`.
```coconut
import sys;map(print,sys.argv)

map(print,os.sys.argv)
```