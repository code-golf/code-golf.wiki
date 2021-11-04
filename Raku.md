Some raku golf tips
* [Tips for golfing in Raku](https://codegolf.stackexchange.com/questions/17732/tips-for-golfing-in-raku) on codegolf.stackexchange.com
* [Raku golf cheatsheet](https://github.com/AlexDaniel/raku-golf-cheatsheet)

Here are some people have shown to me but I didn't find in those links

### English words

You can use uniname https://docs.raku.org/routine/uniname to get a unicode point name for text
```raku
say <zero one two three four five six seven eight nine ten>[get]
```
```raku
say «{lc uniname(48+$++)xx 11}ten»[1,3...*][get]
```
### Character translation
You can use qx https://docs.raku.org/routine/qx to run bash
```raku
get~~say TR/bruh/poop/
```
```raku
say qx!tr bruh poop!
```