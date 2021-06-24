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