- [Algol 68 Genie documentation](https://jmvdveer.home.xs4all.nl/learning-algol-68-genie.pdf)

# Basic Tips
- Most whitespace is optional: `FORiFROM1TO9DOprint(i)OD`
- You can omit different parts of `FOR`:
  - `FORiTO9DOprint(i)OD` - loops from 1 to 9
  - `TO9DOprint(i)OD` - loops 9 times
  - `FORiDOprint(i)OD` - counts up from 1 forever
- Use `(…|…|…)` instead of `IF … THEN … ELSE … FI` or `CASE … IN … OUT … ESAC`
- `MOD` is `%*`, `OVER` is `%`, `**` is `^`

## Numerics

You can set the precision of `LONG LONG INT` and `LONG LONG REAL` to arbitrary numbers of digits by using a pragma like `PRprec=1001PR` (1001 digits). This can appear absolutely anywhere in your code, so put it somewhere that doesn't require any whitespace around it. You can also use `1k` for 1000.

## Parsing Input

Consider whether you might be able to use `evaluate`. eg if each arg is a single integer:

```
FORiTO100DO
INTn;evaluate("n:="+argv(i+4))
# ... do things with n ... #
OD
```

If the format is more complex, you might want to use `getsf`. You could parse two integers separated by a space like this:

```
FORiDO
STRINGa:=argv(i+4);INTx,y;getsf(a,($g$,x,y))
# ... do things with x and y ... #
OD
```

You can use the same format pattern and specify multiple variables. (If there are more variables than format specifiers, the format is reused. This works for output too.)

If the inputs aren't separated by spaces, you can add literals in quotes to the format. You can also use `x` to skip any single character.

## Output

- C-Style format specifiers are useful: use `printf(($%dl$,i))` instead of `printf(($g(0)l$,i))`
- Use `q` instead of `" "`
- Use `n(...)` to replicate something, e.g. `printf($%n(j)q$)` to print `j` spaces (page 155 of the manual)