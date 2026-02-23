- [Algol 68 Genie documentation](https://jmvdveer.home.xs4all.nl/learning-algol-68-genie.pdf)

# Basic Tips
- Most whitespace is optional: `FORiFROM1TO9DOprint(i)OD`
- Use `(…|…|…)` instead of `IF … THEN … ELSE … FI` or `CASE … IN … OUT … ESAC`
- `MOD` is `%*`, `OVER` is `%`, `**` is `^`

## Patterns

- C-Style format specifiers are useful: use `printf(($%dl$,i))` instead of `printf(($g(0)l$,i))`
- Use `q` instead of `" "`
- Use `n(...)` to replicate something, e.g. `printf($%n(j)q$)` to print `j` spaces (page 155 of the manual)