All the Haskell golf tips I know of:
* [Tips for golfing in Haskell](https://codegolf.stackexchange.com/questions/19255/tips-for-golfing-in-haskell)
* [Haskell golf メモ](http://web.archive.org/web/20130407032414/http://kmc.gr.jp/~henkma/golf.html) by henkma (in Japanese, archived).
* [mroman's Haskell golf tips](http://web.archive.org/web/20150223100316/https://mroman.ch/haskellgolf.txt) (archived).

Here's some advice that is often useful on code.golf specifically.

## Handling arguments
```hs
import System.Environment
main=getArgs>>=mapM(putStrLn.f).tail            -- Apply `putStrLn.f` to each arg but the first
main=do _:a<-getArgs;mapM putStrLn[f x a|x<-a]  -- Also useful sometimes, if you need `a`.
```

## Halting
Write a recursive function without an "otherwise" guard to halt when a condition becomes false.
```hs
-- Count down from 5 to 1:
main=f 5
f x|x>0=print x>>f(x-1)
```
This prints `5` `4` `3` `2` `1` and then crashes with `Non-exhaustive patterns in function f`.

## Chars
There is often a way to avoid `fromEnum` and `toEnum`. For example if `c` is a char then `toEnum (fromEnum c + 32)` is better written as `[c..]!!32`.

## Compression
This kind of pattern is useful:
```hs
g '@'="Haskell"
g '#'="golf"
g c=[c]
main = putStrLn ("Tips for @ #ing, that is, code # in @.">>=g)
```

Also, `mapM` is often useful. See [this answer](https://codegolf.stackexchange.com/a/213746/3852) for a nice example.