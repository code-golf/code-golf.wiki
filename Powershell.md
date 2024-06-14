Check out [CGSE Powershell tips](https://codegolf.stackexchange.com/questions/191/tips-for-golfing-in-powershell).

## Left-operand casting

Powershell will always take the type of the left operand to determine what the type of the final expression will be
```
1+"2"      # 3
"1"+2      # "12"
```

## Accessing static methods via instances

You don't need to spell out the entire library name when using the method:
```
[Math]::pow(10,$x)
(0n)::pow(10,$x)

$x=4,2,3
[Array]::sort($x)
$x::Sort($x)
"$x" # 2 3 4

[Array]::Reverse($x)
$x::Reverse($x)
"$x" # 4 3 2
```

## Shortening Property Names (using wildcards)

```
$a.length
$a|% le*

$a.toupper()
$a|% *per

$a.tolower()
$a|% *wer
```

### Shortening Property Names (chars of string)

This feature is also very useful when obtaining the characters of a string (if you're ok with getting the acsii values):
```
$a.tochararray()
[char[]]$a
$a|% t*y
```

The `|% t*y` is short for `| ForEach-Object -Method ToCharArray`

If you happen to want to use the characters (as numbers, e.g. if the string was "1738") instead, make sure to not use `($_-48)`
```
$a|% t*y|%{($_-48)...}
$a|% t*y|%{+"$_"}
```

You can remove the `+` sometimes due to automatic casting.

### Shortening Property Names (regex)

Don't use `-match`, instead use `sls` combined with a `m` wildcard:
```
if($x-match'pattern'){$matches}
$x|sls 'pattern'|% m*
```

### Shortening Property Names with arguments

```
$a-replace'g','r'
$a|% *ce g r
```

Note the string doesn't need quotes because they happen to be cmdlet arguments. Usually you will require them.

## Aliases

Aliases are incredibly useful in powershell golf, some of the main ones include:
```
?         Where-Object
%         ForEach-Object
gu        Get-Unique
sort      Sort-Object
iex       Invoke-Expression
```

## `iex`

`iex` is extremely useful in some cases:
```
(...|measure -s).Sum
...-join'+'|iex

[math]::pow($a,$b)
(0n)::pow($a,$b)
"$a*"*$b+1|iex
```

`...-join'+'|iex` may actually have a bigger save:
```
'+...'*$x|iex
```

## Char ranges

Character ranges are pretty useful in the case that you need them:
```
32..68|%{[char]$_}
' '..'D'|%{$_}
```

## while loop

Instead of the usual while loop:
```
while(condition){}
for(;condition){}
```

You can even put code before the `;` to save another byte if you have any code before the while.

## Joining

If you want to join by spaces you can save a lot of bytes:
```
(...)-join" "
"$(...)"
```

Joining by nothing:
```
(...)-join""
-join(...)
```

If you are joining by a number, you don't need quotes around it. This works for `-split` too.
```
(...)-join'0'
(...)-join0
```

## Getting the value of a regex match
Use a interpolation string instead of the longer function:
```
(regex_match).value
"$(regex_match)"
```