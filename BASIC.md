# Lang Directive
 Standard FreeBASIC is often less concise than other dialects like QBasic and fblite. A large part of this is that FreeBASIC requires explicit variable declaration, whereas the other dialects don't. `Print j+1` is a perfectly valid QBasic program; since `j` hasn't been declared it will default to a value of 0.

 This can be taken advantage of using BASIC's `#lang` directive, which can be placed in a program to switch which dialect it uses. `#lang "qb"` sets the language to QBasic; `#lang "fblite"` sets it to fblite.

 QBasic is often preferable to fblite because it requires less bytes in the lang directive, but QBasic lacks some functions that fblite and FreeBASIC have including `chr()` and `iif()`.

 See [https://freebasic.net/wiki/CompilerDialects](https://freebasic.net/wiki/CompilerDialects) for more info about the differences between dialects.

 QBasic also has a [CGSE tips page](https://codegolf.stackexchange.com/questions/147625/tips-for-golfing-in-qbasic).

# Printing

 `?` is a shorter alias for `Print`, ie. `?"Hello"` vs `Print"Hello"`
 
 When printing a positive signed integer, BASIC will append a space beforehand. One workaround is to declare any integer that will be printed as unsigned. However, the declaration is costly, and sometimes you want to print a signed integer. A better solution is to stringify the integer by concatenating it to a blank string.
```FreeBASIC
' Yuck
dim as ulong i=5:?i
' Better
var i=5;?""&i
' Even shorter in QBasic and fblite!
i=5;?""&i
```
 
# Open strings

If a string literal appears at the end of a line, it doesn't need a closing quotation mark. `?"Hello` is perfectly valid. This also helps with the `#lang` directive since it uses a string, ie. `#lang"qb`.