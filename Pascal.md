## General
* Check tips on CGSE - [Pascal](https://codegolf.stackexchange.com/questions/240117/tips-for-golfing-in-pascal) and [Delphi](https://codegolf.stackexchange.com/questions/20576/tips-for-golfing-in-delphi).
* Prioritise the usage of functions and procedures from the ['System'](https://www.freepascal.org/docs-html/rtl/system/index-5.html) unit, as it's implicitly imported.

## Types
* Use `int8/16/32/64` instead on `integer/longint`.
* Use `word` instead of `int16` if only unsigned integers are needed.
* Use `real` or `comp` instead of `extended`.
* Use a type instead of a range to define an array, for example, `array[word] of word` instead of `array[0..99] of word`.
* Use `integerarray` instead of `array[word] of word`.
* All variables of primitive data types are implicitly set to zero/null/empty state when defined globally.

## Loops
* There are four different loops in Pascal: `for-to` (and `for-downto`), `for-in`, `while-do` and `repeat-until`. 
* Try all of them as they could help to shorten the code. 
* `For` and `while` loops are useful for short, one-operation blocks. 
* `Repeat-until` is usually used when the loop body consists of 2 or more operations, as it's the only type that naturally defines the start and end of the body.

##### Example I (one operation)

* `for i:=1to 100do doSomething(i);`

* `i:=0;repeat i+=1;doSomething(i)until i=100;`

##### Example II (two operations)

* `for i:=1to 100do begin doSomething(i);doSomethingElse(i)end;`

* `i:=0;repeat i+=1;doSomething(i);doSomethingElse(i)until i=100;`

##### Example III (two operations with implicit variable set to 0)

* `var i:word;...for i:=1to 100do begin doSomething(i);doSomethingElse(i)end;`

* `var i:word;...repeat i+=1;doSomething(i);doSomethingElse(i)until i=100;`

## Numbers and keywords
* Sometimes, you can shorten your code by deleting whitespace and/or semicolon between a const number value and a keyword (usually, `do`, `to`, `end`, `then` and `until`).
* FPC processes code from left to right greedily char-by-char and can't process decimal numbers glued together with the keyword `end` (see example III), as it could be parsed as a prefix of a constant written in scientific notation.
* The same error appears when a hexadecimal number is concatenated with keywords that start with a-f, for example, `do`.

##### Example I (for-to)

* `for i:=1 to 100 do doSomething(i);`

* `for i:=1to 100do doSomething(i);`

##### Example II (repeat-until)

* `i:=0;repeat doSomething(i);i+=1;until i=100;`

* `i:=0;repeat doSomething(i);i+=1until i=100;`

##### Example III (end)

* `begin i:=0;repeat i+=1;doSomething(i)until i=100;end. {CORRECT}`

* `begin i:=0;repeat i+=1;doSomething(i)until i=100end.  {ERROR, parsed as 100e and expecting the exponent}`

* `begin i:=0;repeat i+=1;doSomething(i)until i=1e2end.  {CORRECT}`

## HEX and OCT integers
* Use hex or oct representation of any integer to win one or more bytes in combination with the previous idea (number+keyword concatenation).
* For hexadecimal values use `$` as a prefix (`$32 = 50`).
* For octal values use `&` as a prefix (`&62 = 50`).
* Both hex and oct values are distinguishable from the keyword on the left (because of prefix), so you don't need a space between a keyword and a value.

##### Example I (hex superiority)
* `begin doSomething(x);x:=x div 10;end;  {CORRECT}`
* `begin doSomething(x);x:=x div$a;end;   {CORRECT}`

##### Example II (oct superiority)
* `begin doSomething(x);x:=x div 500;end;  {CORRECT}`
* `begin doSomething(x);x:=x div$1f4;end;  {CORRECT}`
* `begin doSomething(x);x:=x div$1f4end;   {ERROR, as FPC is trying to parse "$1f4e" as a hex integer}`
* `begin doSomething(x);x:=x div&764;end;  {CORRECT}`
* `begin doSomething(x);x:=x div&764end;   {CORRECT, oct values don't have 'e' in the range of digits and can't be represented in scientific notation}`

