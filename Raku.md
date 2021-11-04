Some raku golf tips
* [Tips for golfing in Raku](https://codegolf.stackexchange.com/questions/17732/tips-for-golfing-in-raku) on codegolf.stackexchange.com
* [Raku golf cheatsheet](https://github.com/AlexDaniel/raku-golf-cheatsheet)

Here are some people have shown to me but I didn't find in those links

### Character translation
You can use qx https://docs.raku.org/routine/qx to run bash
```raku
get~~say TR/bruh/poop/
```
```raku
say qx!tr bruh poop!
```