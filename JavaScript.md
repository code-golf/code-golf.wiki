# packers
Both a 2 byte:1 char packer and a 3 byte:1 char packer are available for use on https://rucin93.github.io/javascript-parser/, as well as a regpack option for trying to minimize very larger strings with potentially repeating patterns. There are even more packers than that on this page which you can experiment with, but those three see the most common usage.

# Conditions
Rather than using an if statement or a ternary statement, you can very often get away with logical operators. 
```js
// these are generally identical
if(x)print(y)
x&&print(y)

// so are these
if(!x)print(y)
x||print(y)
```
# Parsing to integer value
The easiest way to parse many values to an integer is with bitwise operators. This can often be done with `expression|0`, `expression^0` or `~~expression`. Here are some examples:
```js
5.5|0        // 5
"5"+"6.5"|0  // 56
"0b101"|0    // 5, note that it correctly parses a string in binary notation
5.6+6.6|0    // 12, note low precedence of bitwise OR
~~5.6+~~6.6  // 11, note high precedence of bitwise NOT
[53.2]|0     // 53
[53.2,3]|0   // 0. Anything that cannot be properly parsed becomes 0, no matter the original type.
```
# Incrementing and decrementing
An alternative method of incrementing and decrementing to `+1` and `-1` is to use `-~` and `~-`. This can make a difference when you need something with higher precedence than addition, or when the original value may need to be parsed to a number first
```js
~-5         // 4
-~5         // 6
~-"5"       // 4
~-[][1]     // -1, gets coerced from undefined
```

# Comma separation
If you separate expressions by a comma, they will still be evaluated as separate expressions, but they can behave as a single line of code. This means you can have multiple expressions in a loop structure without requiring curly braces.
```js
for(x of y){foo(x);print(x)}
for(x of y)foo(x),print(x)
```
Comma separation has another use in square bracket indexing and in expressions in parentheses. Every expression will be evaluated, but only the last one will be the return value.
```js
[0,1,2][print(2),1]         // prints 2, returns 1
(print(2),1)                // prints 2, returns 1
/* 
  all three expressions get evaluated if x is truth-y.
  the return value is 5 if x is truth-y.
*/
x&&(foo(x),x*=2,print(y),5) 
```

# Multiple print arguments
You can pass multiple arguments to the functions `print`, `write` and `console.log`. Each argument will be printed, separated by spaces. 
```js
print("Hello","World!")  // prints "Hello World!"
print(...[1,2,3])        // spread operator turns each element into an argument, so this prints "1 2 3"
```
This can occasionally be used to save a byte when trying to print some value followed by a space.
```js
print(x," ")
print(x,"")
```

# Function arguments
If you supply more arguments to a function than that function takes, those arguments will be evaluated as expressions even though they will not be used by that function.
```js
/* 
  replaceAll only takes 2 arguments so the return value of print(z) is ignored, 
  but z will be printed
*/
str.replaceAll(x,y,print(z))
```
If a function takes no arguments, this means you can add an expression without the cost of any kind of expression separator.
```js
// consider these two functions that each take no arguments
f=()=>3
g=()=>4
// then these two lines do the same
x=f(),y=g()
y=g(x=f())
```

# Functions are objects
If you need to define an array, and you have already defined a function in your code, you may be able to use that function as an array to save the bytes from having to separately define an array.
```js
f=x=>x+2
f[2]=5
print(f[2]) // prints 5
```
Note: since this object is of type Function and not of type Array, this object will not have access to any methods of Array.

# Functions can be strings
If you compare a string to a function, that function will be converted to a string for the comparison. For example, `"x">(b=>b+2)` will be evaluated as `"x">"b=>b+2"`. If you have a function with only one argument, you can sometimes pick its argument's name to be useful for specific comparisons.
```js
/*
  since "$" just barely has a higher ASCII value than " " 
  you can often get away with this as a means for checking if something is a space
*/
f=$=>$+2
x<f 
/*
  lowercase letters have higher ASCII values than uppercase letters, 
  so you can use this to check if a letter is uppercase
*/
f=a=>$+2
x<f 
```
Using `x<f` here is shorter than `x<"a"` by two bytes.