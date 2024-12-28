- [Tips for golfing in Clojure](https://codegolf.stackexchange.com/questions/2848/tips-for-golfing-in-clojure)

## Basic Tips
- Use `prn` instead of `println` for numbers and quotes
- Many JDK classes and methods are available. See Babashka's [classes.clj](https://github.com/babashka/babashka/blob/master/src/babashka/impl/classes.clj) for an exact list.
- `N` and `M` suffixes on numeric literals create `BigInt` and `BigDecimal` values, respectively. Clojure `BigInt` is distinct from Java `BigInteger`, but you can convert with the `biginteger` fn.
- Often you can use a quote instead of a string, e.g. `"Fizz"` => `'Fizz`. Also it will work with `prn`
- A Lisp formatter implementation is available as `clojure.pprint/cl-format`. It can be useful in some situations, despite the long name.
- Babashka provides these namespace aliases:
  - `clojure.set` as `set`
  - `clojure.string` as `str`

## Reference
- [ClojureDocs](https://clojuredocs.org/core-library) for a list of all core forms.
- [Babashka book](https://book.babashka.org/) for Babashka-specific details.

# Looping over arguments
```clj
(mapv #(println %)*command-line-args*)
(doseq[a *command-line-args*](println a))
```

Usually `mapv` is best, but `doseq` is better when you have other nested short fns.

# Indexing
There're a few different ways to get a value from a sequence:
```clj
(ds idx)               ; Shortest, but only works for vectors, sets, and maps; no default and errors when out of range
(ds idx default?)      ; Has default, but only works for maps
(get ds idx default?)  ; Nil/default when out of range, but only for indexed sequences
(nth ds idx)           ; Works for all sequences, even lazy ones
```

# Conditionals
```clj
(if cond x y)          ; Short circuits, you can leave the false section out to return nil, needs a truthy or (falsey/nil) condition
(and/or cond x)        ; Short circuits, multiple conditions
(case n v x default)   ; Short circuits, checks specific values, has default
({v x}n default)       ; Same as case, but no short circuit
([x y]n)               ; Needs a numeric 0/1 condition
(get[x y]n default)    ; 0/1 condition or non-short-circuiting default
```

# Syntax-quoting

[Syntax-quoting](https://clojure.org/reference/reader#syntax-quote) can be used instead of sequence fns in a variety of cases:

```clj
(concat a b)
; vs
`(~@a~@b)

(cons a b)
; vs
`(~a~@b)
```

All sequences work inside syntax-quoting, including strings, sets, maps, and `nil`.

Vector and set literals can also be used:

```clj
(conj s a)
; vs
`#{~@s~a}
; vs
`[~@s~a]
```

Map literals work too, but require an even number of forms inside.