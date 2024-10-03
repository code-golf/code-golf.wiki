- [Tips for golfing in Lisp](https://codegolf.stackexchange.com/questions/79719/tips-for-golfing-in-lisp)
## Simple saves
* `nil` -> `()`
* `and` -> `if` (if it has 2 arguments)
* `(loop for...` -> `(loop as...`
* `(concatenate'string a b)` -> `(format()"~a~a"a b)`
* Large numbers can be compacted by writing them in base 36 with the prefix `#36r`.

## Using `quote` as a variable
Sometimes, it is possible and helpful to use `quote` as a variable, since `'foo` is short for `(quote foo)`. To use `quote` in an expression, use dotted pair notation. Lisp parses this notation like a list literal, so the following non-whitespace character must be alphanumeric or an opening parenthesis; it must also be second-to-last in its form, so that it forms a dotted *pair*.
```
; Example:
(dotimes(i 10)(format t"~d ~a~%"i"potato")) ; this
(dotimes'10(format t"~d ~a~%".'"potato"))   ; is equivalent to this,
(dotimes'10(format t"~d ~a~%".'"potato"())) ; but this will fail to compile
```

## Reference
* The [Common Lisp Hyper-Spec](http://www.lispworks.com/documentation/HyperSpec/Front/Contents.htm) has a useful alphabetical list of functions.
* The [Implementation Notes for GNU CLISP](https://clisp.sourceforge.io/impnotes/index.html) have information specific to the version of Lisp used on code.golf.