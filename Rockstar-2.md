### Printing

- Rockstar 2 introduced `print`, but you can still use `say` to save two bytes.
- Both `print` or `say` append a newline to the output. Rockstar 2 introduced `write`, which is functionally equivalent, but doesn't append a newline to the output by default.

### Initialization

Unlike Rockstar 1, you can remove all whitespace when initializing variables.

```
x=0
y=1
```
Discarding the newline saves an additional byte for initializations done at the start of your program.
```
x=0y=1
```