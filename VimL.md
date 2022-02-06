# Normal mode

Normal vim commands can be entered with the `norm` command. For example, to insert the numbers 1 through 10, you might write:

```vim
norm10O0<Esc>V(g<C-a>
x
```
Where `<Esc>` is a literal escape char (0x1b), and `<C-a>` is a literal 0x01.

Note that a space is not required between a command name and a digit (or any character `[^A-Za-z]`).

# Command Mode

## Variables

### Special Variable `_`

You can use `_` as a variable name to save space around `if`, `let`, `for`, etc...
```vim
for n in range(10)
pu=n
endfo
x
```
becomes
```vim
for_ in range(10)
pu=_
endfo
x
```

### Registers

Registers can also be used as variables, which can save bytes:

```vim
for@0in range(10)
pu
endfo
x
```

Registers can also be used without being explicitly declared:

```vim
for_ in range(10)
let@0.=_
endfo
pu!
x
```