## General
* Try the tips from CGSE - [Pascal](https://codegolf.stackexchange.com/questions/240117/tips-for-golfing-in-pascal) and [Delphi](https://codegolf.stackexchange.com/questions/20576/tips-for-golfing-in-delphi).
* Prioritise the usage of functions and procedures from the ['System'](https://www.freepascal.org/docs-html/rtl/system/index-5.html) unit, as it's implicitly imported.
* Check out ["Tips to get smaller code"](https://www.freepascal.org/docs-html/prog/progse51.html#x255-26900011.5) in the official doc. /s

## Types
* Use `int8/16/32/64` instead on `integer/longint`.
* Use `word` instead of `int16` if only unsigned integers are needed.
* Use `real` or `comp` instead of `extended`.
* Use a type instead of a range to define indices of an array, for example, `array[word] of word` instead of `array[0..99] of word`.
* Use `integerarray` instead of `array[word] of word`.
* All variables of primitive data types are implicitly set to zero/null/empty state when defined globally.

## Numbers and keywords
* Sometimes, you can shorten your code by deleting whitespace and/or semicolon between a const number value and a keyword (usually, `do`, `to`, `end`, `then` and `until`).
* FPC reads code from left to right greedily char-by-char and can't process decimal numbers glued together with the keyword `end` (see example III), as it could be parsed as a prefix of a constant written in scientific notation.
* The same error appears when a hexadecimal number is concatenated with keywords that start with a-f, for example, `do`.

##### Example I (for-to)

```pascal
for i:=1 to 100 do doSomething(i);
```

```pascal
for i:=1to 100do doSomething(i);
```

##### Example II (repeat-until)

```pascal
i:=0;repeat doSomething(i);i+=1;until i=100;
```

```pascal
i:=0;repeat doSomething(i);i+=1until i=100;
```

##### Example III (end)

```pascal
begin i:=0;repeat i+=1;doSomething(i)until i=100;end.
```

```pascal
begin i:=0;repeat i+=1;doSomething(i)until i=100end.
{❌ ERROR, parsed as 100e and expecting the exponent}
```

```pascal
begin i:=0;repeat i+=1;doSomething(i)until i=1e2end.
{✅ NO ERROR}
```

## HEX and OCT integers
* Use hex or oct representation of any integer to win one or more bytes in combination with the previous idea (number+keyword concatenation).
* For hexadecimal values use `$` as a prefix (`$32 = 50`).
* For octal values use `&` as a prefix (`&62 = 50`).
* Both hex and oct values are distinguishable from the keyword on the left (because of prefix), so you don't need a space between a keyword and a value.

##### Example I (hex superiority)
```pascal
begin doSomething(x);x:=x div 10;end;
```
```pascal
begin doSomething(x);x:=x div$a;end;
```

##### Example II (oct superiority)
```pascal
begin doSomething(x);x:=x div 500;end;
```
```pascal
begin doSomething(x);x:=x div$1f4;end;
```
```pascal
begin doSomething(x);x:=x div$1f4end;
{❌ ERROR, FPC is trying to parse "$1f4e" as a hex integer}
```
```pascal
begin doSomething(x);x:=x div&764;end;
```
```pascal
begin doSomething(x);x:=x div&764end;
{✅ NO ERROR, oct values don't have 'e' in the range of digits and can't be represented in scientific notation}
```

## Loops
* There are four different loops in Pascal: `for-to` (and `for-downto`), `for-in`, `while-do` and `repeat-until`. 
* Try all of them as they could help to shorten the code. 
* `For` and `while` loops are useful for short, one-operation blocks. 
* `Repeat-until` is usually used when the loop body consists of 2 or more operations, as it's the only type that naturally defines the start and end of the body.

##### Example I (one operation)

```pascal
for i:=1to 100do doSomething(i);
```

```pascal
i:=0;repeat i+=1;doSomething(i)until i=100;
```

##### Example II (two operations)

```pascal
for i:=1to 100do begin doSomething(i);doSomethingElse(i)end;
```

```pascal
i:=0;repeat i+=1;doSomething(i);doSomethingElse(i)until i=100;
```

##### Example III (two operations with a variable implicitly set to 0)

```pascal
var i:word;{...}for i:=1to 100do begin doSomething(i);doSomethingElse(i)end;
```

```pascal
var i:word;{...}repeat i+=1;doSomething(i);doSomethingElse(i)until i=100;
```

## Arguments number
* `argc` is an integer variable (not a constant), which is always available, even if a hole doesn't need arguments to extract (in this case, `argc = 1`).
* If you need only one integer variable and you use it three (or fewer) times, consider `argc` as it's already predefined, and there is no need to write the `var` section.

##### Example
```pascal
var i:word;begin for i:=1 to 100 do doSomething(i);end.
```
```pascal
begin for argc:=1 to 100 do doSomething(argc);end.
```

## String to Number parsing
* There are at least 5 different ways to parse a string as an integer:
  * `Val` is the simplest way to do this. This procedure lives in `system` unit, so you don't need to import anything. The main difference, it saves the result of parsing in the second argument and returns nothing (because of the "procedural" nature).
  * `StrToInt` is a function in `sysutils` which transforms a string to a single integer value.
  * `Numb2Dec` is a function in `strutils`, does the same as `StrToInt` but also requires an integer base.
  * `TStringHelper.toInt64()` is a string method, available when the directive for long strings is enabled (`{$H ON}` or `{$H+}`).
  * `Sscanf` is a function in `sysutils`, works in the same way as in C and C++. It is longer than the other methods, but it allows you to parse complex strings and simultaneously initialise more than one variable.
* To decide what procedure, function or method to use, consider a few things:
  * Do you need the result of this parsing returned from a function and available immediately to process or should it be stored in a variable?
  * What units are already imported? Are long strings already available?
  * How many values are need to be parsed from one line/string?

##### Example
```pascal
var x:int32;s:string='90210';begin val(s,x);writeln(x+1)end.
```
```pascal
uses sysutils;var s:string='90210';begin writeln(strtoint(s)+2)end.
```
```pascal
uses strutils;var s:string='90210';begin writeln(numb2dec(s,10)+3)end.
```
```pascal
uses{$H+}sysutils;var s:string='90210';begin writeln(s.toint64()+4)end.
```
```pascal
uses sysutils;var x:int32;s:string='90210';begin sscanf(s,'%d',[@x]);writeln(x+5)end.
```

## CTRL-format for characters
* In Pascal, you may use `ctrl+<char>` as an alternative way to represent some characters.
* In code, you write it as `^<char>`, for instance, `^j`.
* This may shorten your code by 1 byte as you don't need to use quotation marks.

##### Example (^` vs ' ')
```pascal
{$H+}
uses sysutils;begin writeln('code golf'.split(' ')[1]);end.
```
```pascal
{$H+}
uses sysutils;begin writeln('code golf'.split(^`)[1]);end.
```

##### Most useful replacements
```
^@ --> '\0'
^i --> '\t'
^j --> '\n'
^m --> '\r'

^` --> ' '
^< --> '|'
^> --> '~'

^a..^z --> char(1)..char(26)
^0..^9 --> 'p'..'y'
```

## Variant
* Use `variant` data type when you need to store values of different types in the same variable.
* Sometimes, it could help to replace expensive (in golf context) writing or value transformation.

##### Example (FizzBuzz mock)
```pascal
{n bytes}
var i:word;s:string;
begin
 for i:=1 to 100 do begin
  s:=getFizzBuzzString(i);
  if s=''then write(i);
  writeln(s);
 end;
end.
```
```pascal
{n-3 bytes}
var i:word;s:variant;
begin
 for i:=1 to 100 do begin
  s:=getFizzBuzzString(i);
  if s=''then s:=i;
  writeln(s);
 end;
end.
```

## Packer
### 2:1
* Compress your Pascal code to utf-16 as usual (for example, with the following script: [[tio.run]](https://tio.run/##lZXNSsQwEIDvfYogK0lQCk3S/ChePPgUHla3UQs1DW0XcV@@tkXc0cLU0ENmJsPAfB808XN4a4O0sRsPbeXJHaGUjs/@tQ4ZIR9dPfgmsILf/sQCxPShPp0oKCh4eX/8fbnqNiC2WONqVFFg7YWEifrbuhqmYWLQyS5pQQFhCZm0otDoZMhLuK0VJeQlUYUyzaGEvGSaRYVaVJCX2rSoIC@FWlRpFkvIq0yzWKIWS8ir3LSoIS@NWtRpFjXkpdMsGtSigbzMpkUDeRnUokmzaCEvm2bRohYt5GU3LTrIy6EWXZpFB3m5f1nMfKjycfrn552PzdPBM7qj14Q@7ig/l/ZLaT@V@qGrI@NZVr@Qxgc2PxqcXBJxMz0XhHy/IRfTd7Uk2aF9j53ve19N9bmS@zAfjOeVXwJ6LDTlWezqMLBzOx@/AA "Python 3.8 (pre-release) – Try It Online")).
* Note: you need to escape '$' and '`' characters (the script above does it for you).
* Paste your utf-16 output in the following unpacker, make it a bit shorter by removing newlines and submit it.
* Note: if the hole you're submitting for doesn't have any arguments, you may remove the "fpexecv(...)" call and run "./a" directly in "fpsystem(...)". 
* The overhead is 161 bytes, so the usage of this packer makes sense only for Pascal code longer than 322 bytes.

```pascal
uses{$H+}unix;
var c:wchar;s:string;
begin
for c in utf8decode('PACKED_CODE_UTF16')do s+=chr(ord(c)and$FF)+chr(ord(c)>>8);
fpsystem('echo "'+s+'">a;fpc a>-');
fpexecv('./a',argv)
end.
```