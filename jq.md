- [Tips for golfing in jq](https://codegolf.stackexchange.com/questions/233883/tips-for-golfing-in-jq)
- [jq manual](https://jqlang.github.io/jq/manual/)
- [jq playground](https://jqplay.org/)

# Basic Tips

- Use `$ARGS[][]` instead of `$ARGS.positional[]` to save 9 bytes
- Use `/` instead of `split`
- `@sh` instead of `join(" ")` (doesn't work on strings)
- `add` instead of `join("")` (only works on strings)
- `[x[]|y]` instead of `x|map(y)`

    Often you can do basic operators directly, eg. `[x[]+1]` to add one to every element of `x`
- `x[]` "unpacks" `x` to be parsed into a pipeline or outputted - `[1,2,3][]` outputs the elements on separate lines