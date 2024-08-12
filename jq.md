- [Tips for golfing in jq](https://codegolf.stackexchange.com/questions/233883/tips-for-golfing-in-jq)
- [jq manual](https://jqlang.github.io/jq/manual/)
- [jq playground](https://jqplay.org/)

# Basic Tips

- Use `$ARGS[][]` instead of `$ARGS.positional[]` to save 6 bytes
- Use `/` instead of `split`
- `@sh` instead of `join(" ")`