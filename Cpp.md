# General
- Many tips on the [C wiki page](./C) also apply to C++
- Read [tips for golfing in C++ on the codegolf stack exchange](https://codegolf.stackexchange.com/questions/132/tips-for-golfing-in-c).
- A list of builtins is available [here](https://github.com/llvm/llvm-project/blob/main/clang/include/clang/Basic/Builtins.def).

# Output
If you are familiar with or translating from C:
- `__builtin_printf` can be used in place of `printf` without including any header
- You can `#import<ios>` to include common C I/O functions.