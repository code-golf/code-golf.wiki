- [Tips for golfing in AWK](https://codegolf.stackexchange.com/questions/13014/tips-for-golfing-in-awk)
- [GNU AWK manual](https://www.gnu.org/software/gawk/manual/html_node/index.html)

## Tips
- Use `END` instead of `BEGIN` for holes without input
- The `~` and `!~` operators check if a string matches a regex
- Set the `IGNORECASE` variable to enable case insensitive string comparisons
- Use the [predefined variables](https://www.gnu.org/software/gawk/manual/html_node/Built_002din-Variables.html)
- Bitwise operators are available as functions: `and()`, `or()`, …
- Load the ordchr extension with `@load"ordchr"` to access the `ord()` and `chr()` functions