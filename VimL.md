For people completely new to vim check out the `vimtutor` command. It is a 30 minutes hands-on tutorial. It should be available in a terminal if you have vim installed. Also available in other languages e.g. `vimtutor fr`

# Normal mode

Normal vim commands can be entered with the `norm` command. For example, to insert the numbers 1 through 10, you might write:

```vim
norm10O0<Esc>V(g<C-a>
x
```
Where `<Esc>` is a literal escape char (0x1b), and `<C-a>` is a literal Ctrl-A (0x01).

Note that a space is not required between a command name and a digit (or any character `[^A-Za-z]`).

## Macros

Unfortunately, macros cannot be stored in registers using `q` as one would expect (the register is instead _cleared_ (after being created if necessary)). However, a number of auto-registers can be used for the same purpose, including:

 - `@"` - Last delete or yank
 - `@0` - Last yank
 - `@1`, `@2`, `@3`, etc. - Last "long" delete (full line or more), second to last delete, third to last delete, etc.
 - `@-` - Last "short" delete (less than a full line)
 - `@.` - Last inserted text (specifically, in normal mode with one of `i`, `I`, `a`, `A`, `o`, `O`, `r`, `R`, `s`, `S`, `c`, `C`).
 - `@=` - Expression register, eg. `99@='YpkJ'`

For example, to copy a line, paste it below and increment 10 times, you might write this:

```vim
i
0Yp<C-a>
.
norm~D10@-
x
```

A few things to note:
 - Full line yanks and deletes will contain a trailing newline, that will be executed as part of the macro.
 - Control characters inserted in command mode (as above) do not require escaping (with `<C-v>`), but do when inserted in normal mode.
 - It is also possible to yank/delete directly into a register, e.g. `"aY`.

## Recursive Mappings

Recursive mappings are a good alternative to recursive macros: they require less escaping, and even when no escaping is needed, they are no longer than the equivalent `@=` macro definition.

```vim
nm^ ...^|norm^
norm@='...@@'
```

`|` needs to be escaped as `\|` and `^V` needs to be escaped as `^V^V`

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

Note that `+=` and `-=` are not allowed with registers, as they are implicitly strings.

You can save one byte over `let` in a particular case:

```vim
let@1=xyz
   Vs
pu=xyz|d
```

Useful for code.golf: `pu!=args` puts all arguments on a new line and leaves a blank line at the end, which does not break the diff.

## Command mode with normal mode

If you are using a lot of commands, it becomes beneficial to call them from normal mode.

Save when declaring many variables:
```vim
cm^ <CR>:let 
norm:^a=1^b=2^c=3^d=4<CR>
```
or:
```vim
norm i:let a=1|<C-p> b=2|<C-p> c=3|<C-p> d=4<ESC>dd@1
```

Save when looping:
```vim
norm20O:let@a=@a+1|pu a<ESC>V{d@1
```

Save with auto-completion:
```vim
norm:let a=rang<C-a>99)<CR>
```
# Regex

Vim regex requires a lot of escaping, so just add a `\v` to the start of your regex to activate 'very magic' parsing mode, where the regex will now act like most other languages.

Great [post](https://vi.stackexchange.com/questions/3036/is-lookaround-possible-in-vims-regex-system) about lookarounds for vim regex

Consider using `&` instead of `@=` <https://vim-jp.org/vimdoc-en/pattern.html#/branch>

# Links

Quickref for norm mode - https://vim-jp.org/vimdoc-en/quickref.html#quickref

Builtin list for command mode - https://vimhelp.org/builtin.txt.html#

Udioica on golfing macros:
- https://www.reddit.com/r/a:t5_2uiv7/comments/wmtep/abusing_macros_part_1_normal/
- https://www.reddit.com/r/a:t5_2uiv7/comments/x049u/abusing_macros_part_2_the_macro/

Udioica's blog explains in details some of his vimgolf solutions: http://udioica.blogspot.com/