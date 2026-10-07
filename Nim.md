# Universal function call syntax
Instead of
```nim
function(arg)
```
use
```nim
function arg
```
or
```nim
arg.function
```
Instead of
```nim
function(arg1,arg2)
```
use
```nim
arg1.function arg2
```

# Avoiding indented rows
Instead of
```nim
if condition:
 instruction
```
use
```nim
if condition:instruction
```
The same trick works for loops and even `proc`s definitions. You can further avoid the leading spaces by separating instructions by `;` instead of newlines.

You can also replace all indentation by parentheses.

```nim
for x in..10:
 for y in..10:
  if x+y>5:echo x+y
```
Can become:
```nim
for x in..10:(for y in..10:(if x+y>5:echo x+y))
```

or even shorter:

```nim
for x in..10:(for y in..10:
if x+y>5:echo x+y)
```

# Creating `seq`s of `string`s
Use
```nim
"item1,item2,item3,item4,item5,item6,item7,item8".split','
```
to create a list of strings. This requires importing the `strutils` module and saves 2N-16 characters (where N is the number of items and assuming you already import something).
If none of the items contain a whitespaces, use 
```nim
split"item1 item2 item3 item4 item5 item6 item7 item8"
```

You can also use the `split` function from `re` instead for a shorter import, though it requires a regex splitter.
```nim
"item1,item2,item3,item4,item5,item6,item7,item8".split re","
```

# Type inference in `proc` headers
Use default values for parameters to avoid having to declare their type. For example
```nim
proc f(n=0,s="")=...
```
saves 2+4 characters.

Furthermore, you can declare the output type to be `auto` (or even deprecated `any`) to save additional bytes.

# Multiple variable declarations
Multiple variables can be declared using a single `var` keyword like
```nim
var x,y,z=0
```
or
```nim
var
 x=0
 y=1
 z=2
```

# ARGV

There are several options:
* `getopt`, from `getopt` (available through `prelude`). This is usually best, however it can't be used when any arguments start with `-`. (eg Proximity Grid, sometimes ROT13)
* `paramStr`, from `os`. This can be better on holes that don't require `prelude` and only use each arg once.
* `commandLineParams`, from `os`. Though very long, it can still be useful if want to work with args as an array without looping over them.

Examples:

```nim
# single arg reference with getopt
include prelude
for x in getopt():echo x[1]
```

```nim
# multiple arg references with getopt
include prelude
for _,x,_ in getopt():echo x,x
```

```nim
# paramStr
import os
for i in 1..99:echo i.paramStr
```

```nim
# commandLineParams
import os
echo commandLineParams().join "\n"
```

# Boolean access
Instead of
```nim
=if x>0:A else:B
```
use
```nim
=[B,A][1.min x]
```

Instead of
```nim
=if condition:A else:B
```
use
```nim
=[B,A][int condition]
```

# Logical `and`
Logical `and` involving easily-negated bools, like
```nim
a==5 and b
a>5 and b
```
can be replaced with `<` and `>`:
```nim
a!=5<b
a<=5<b
```

# Heavy replacing
For replacement heavy solutions, use
```nim
import re
let r=replace
```
or ```multiReplace```.

# Mappings
Instead of using `table`s or `case` constructs, use two arrays of matching length. Find the index of a key using `find` and use that to access the value in the other array.

# Functional programming
Use `map`, `filter`, `all` (or/and "It" variants) etc. from `sequtils` module.

# Include
Use
```nim
include prelude
```
to import modules `os, strutils, times, parseutils, hashes, tables, sets, sequtils, parseopt, strformat`.
Furthermore, depending on what modules you need, you can find some module that imports what you need and include that instead. Some examples of such modules:

| Module          	| Imports          				|
|-----------------	|---------------				|
| cgi                   | strutils, os, strtabs, cookies, uri   |
| tables 		| since, hashes, math, algorithm		|
| times 		| strutils, math, options, since, winlean, time_t		|
| math 			| since, bitops, fenv				|
| net 			| since, nativesockets, os, strutils, times, sets, options, monotimes, ssl_config, winlean, openssl, ssl_certs, winlean		|
| json 			| hashes, tables, strutils, lexbase, streams, macros, parsejson, options, since			|
| oids 			| hashes, times, endians, random, decode_helpers		|
| re 			| pcre, strutils, rtarrays		|
