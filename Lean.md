## The main function

The possible types of `main` function are the following:

```
IO Unit
List String -> IO Unit
```

The arguments are passed as `List String`. If the type of `main` is not fully specified, it compiles only if the type inference resolves it to one of the two.

(Other return types such as `IO PUnit` and `IO UInt32` exist, but they are not really relevant to solving Code Golf holes.)

## Built-in number types and operations

Lean has `Nat` (arbitrary precision nonnegative integer), `Int` (arbitrary precision signed integer), `Float` (64-bit float), `Rat` (arbitrary precision rational) types. Size-limited integers (`[U]Int[8,16,32,64]`, `USize`, `ISize`) also exist, but you likely won't need them for golfing.

`Nat` can coerce to `Int`, and `Nat` and `Int` can coerce to `Rat`.

Most common operations (binary `+ - * / %`, unary `-`) are defined as usual and work as expected.

* For `Nat`, if `a < b`, `a - b` evaluates to 0. An equivalent mental model is `max(a - b, 0)`.
* `^` is binary exponentiation. All common bitwise operators exist but are in tripled form: bitwise AND, OR, XOR, NOT, shift-left, shift-right are `&&&`, `|||`, `^^^`, `~~~`, `<<<`, `>>>` respectively.
* The default division mode of `Int` is Euclidean division `.ediv / .emod`. Alternative modes are available: truncated division `.tdiv / .tmod` (round-quotient-towards-zero), flooring division `.fdiv / .fmod` (round-quotient-down), balanced division `.bdiv / .bmod` (balanced-remainder, such that `-y/2 <= x.bmod y < y/2` where `y/2` is rational)
* Integer literals (`123`) default to type `Nat`. Prepending `-` makes it an `Int`.
* Decimal literals (`1.1`) default to type `Float`, but you can type-ascribe it to `Rat` instead.

## Imperative programming

This part is quite easy to find in the reference manual, and most can be found [on this page](https://lean-lang.org/doc/reference/latest/Functors___-Monads-and--do--Notation/Syntax/#The-Lean-Language-Reference--Functors___-Monads-and--do--Notation--Syntax). Brief summary and some highlights:

* The `do` block supports most constructs you can find in other imperative languages, such as mutable variables (`let mut`), if-then/if-then-else/unless, for-in, while, repeat, repeat-until, continue, break, and early return.
* Use `Id.run do` to do some imperative computation in a pure function. This probably isn't a golfy method, but will get you started quickly.
* You can specify multiple iterators in a for loop e.g. `for x1 in list1, x2 in list2 do ...`. This runs all iterators in lockstep as if they are zipped, and stops when the shortest iterator stops.
  * One useful application is to attach index to list/array iteration, a la `enumerate` in Python.

## List/Array indexing

Indexing notation comes in multiple forms:

* `a[i]` returns the `i`-th element of `a`, but only typechecks if "indexing is valid" can be proven automatically
* `a[i]'h` does the same, with user-supplied proof `h`
* `a[i]?` returns an Option
* `a[i]!` panics if out of bounds (see Panic section below)

Inside a for-loop or an if-branch, you can write `for h:i in 0...10` or `if h:i < 10 then` to create a proof of range of `i`.
This is then picked up by the indexing auto-prover, which may save some `!`s in indexing.

## Sorry

If you need a non-indexing proof and you don't have one right away, often the best bet is to throw `sorry` at it.
It fills any proof goal at the cost of emitting a compile-time warning.

## Panic in Lean

Due to how the theory of Lean works, `panic` of type `a` is designed to evaluate to the default element of type `a`. This propagates to actual execution, which means `[0,1,2][3]!` will give a panic message on stderr, but then evaluate to the default element of `Nat` (0) instead of aborting.

## Termination and `partial def`

If you use recursion or a loop in `Id` monad when defining a function, you will sometimes be asked to prove its termination manually. The compiler can figure it out in many cases, such as a strictly decreasing `Nat`, or a strictly increasing integer that stops at a certain point. If it fails, you can always change your `def` to `partial def`, at the cost of 8 bytes. Note that `partial` doesn't mean partial in the Haskell sense: if you use pattern-matching-def syntax for an argument, you need to provide all branches no matter what.