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

You can set the precision of `LONG LONG INT` and `LONG LONG REAL` to arbitrary numbers of digits by using a pragma like `PRprec=1000PR` (1000 digits). This can appear absolutely anywhere in your code, so put it somewhere that doesn't require any whitespace around it.

## Parsing Input

If each input is a single integer, minimal structure looks like this:

```
FORiDO
STRINGa:=argv(i+4);INTn;getsf(a,($g$,n))
# Now n has the integer value #
OD
```

For multiple integers separated by spaces, you can use the same format pattern and specify multiple variables. (If there are more variables than format specifiers, the format is reused. This works for output too.)

If the inputs aren't separated by spaces, you can add literals in quotes. You can also use `x` to skip any single character.

## Output

- C-Style format specifiers are useful: use `printf(($%dl$,i))` instead of `printf(($g(0)l$,i))`
- Use `q` instead of `" "`
- Use `n(...)` to replicate something, e.g. `printf($%n(j)q$)` to print `j` spaces (page 155 of the manual)