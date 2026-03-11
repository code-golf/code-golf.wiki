## Basic tips
- `nil` -> `()`
- `(if(= x 0)a b)` -> `(if x b a)`
- `(if(not a)b)` -> `(or a b)` (if the return is not needed)
- Replace conditional blocks `{}` with `and` or `or` chains if the return values allow it
- `(if(list:contains? lst val)...)` -> `(or(<(list:find lst val)0)...)`
- Newlines can appear literally in strings
- Use a function call to replace multiple independent `let` declarations
- `while` is usually suboptimal for simple loops; prefer `list` methods (see below)

## Importing
- Always use glob imports: `(import std.List) ... list:map` -> `(import std.List:*) ... map`.
- Note the [VM builtins](https://arkscript-lang.dev/docs/tutorials/language/) and [C++ builtins](https://github.com/ArkScript-lang/Ark/blob/dev/src/arkreactor/Builtins/Builtins.cpp): `(import std.Sys:*) ... sys:args` -> `builtin__sys:args`.
- If using functions from many files, try `(import std.Prelude)`, which provides all standard library files, but cannot be globbed.
- The standard library is *big*, with many useful functions (e.g. `list:permutations`, `math:prime?`, ...).
- `std.Range` is almost never necessary; use `list:map` and `list:iota`.
- Complex numbers require `math:complex-*` functions, which are expensive; simply implement them yourself using pairs of numbers.
- Recursion can be used to avoid imports altogether for sequence holes.
