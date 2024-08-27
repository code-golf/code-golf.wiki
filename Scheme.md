- [Tips for golfing in Racket / Scheme](https://codegolf.stackexchange.com/questions/77129/tips-for-golfing-in-racket-scheme)
- Some tips from the [Lisp](./lisp) page can be applied to Scheme

## Basic tips
- Use `(1+ …)` or `(1- …)` instead of `(+ … 1)` or `(- … 1)`
- Symbols can sometimes be used instead of strings: `(display'Foo)` instead of `(display"Foo")`
- `(unless(…)…)` is shorter than `(when(not(…))…)`
- Use `(cdr(command-line))` instead of `(command-line-arguments)`

## `do` form

`do` is an iteration construct:
```scheme
;; Add all numbers between 1 and 10:
(do ((i   1 (1+ i))
     (sum 0 (+ sum i)))
  ((> i 10) sum) ; if i>10: break and return sum (55)

  (display sum)
  (newline))
```