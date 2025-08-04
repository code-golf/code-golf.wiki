# General
* Use single letter variables and function names
* Reuse variables where possible and useful
* Create own functions only where absolutely necessary. Put as much code into main as possible.
* Strip all unnecessary white spaces and newlines
* Include only absolutely necessary libraries (no "stdlib.h" and "stdio.h" for example!)
* Additional tips and tricks: [tips-for-golfing-in-c](https://codegolf.stackexchange.com/questions/2203/tips-for-golfing-in-c)
* If a thing like a string length never changes, use a constant value instead of strlen()
* If you need to use big constants like `10000`, write it in scientific notation as `1e4`.
* Initialize variables in the init part of a for-loop, to save one `;` and not before a for-loop

# Omitting the `int` keyword
Declarations in the global scope and in function parameters implicitly default to an `int` type, meaning the keyword may be dropped in these cases.

Instead of:
```c
int a,b[5],c;
int main(int argc){...}
```
Use:
```c
a,b[5],c;
main(argc){...}
```

TCC normally doesn't allow pointer declarations without specifying a type.

```c
*p; // error: declaration expected
```

But TCC accepts pointer declarations as subsequent elements in a list:

```c
a,*p;
// works like
int*p,a;
```

# BSS section
Variables and arrays declared in the global scope of a program (that is, outside of a function) are initialized to 0.

Instead of:
```c
a=0,b=0,c=0;main(){...}
```
Use:
```c
a,b,c;main(){...}
```

# K&R-style syntax for function parameters
In certain cases, it may be shorter to specify function parameter types separately.
Instead of:
```c
int func(int a, int b, char c, char *d, int e) { ... }
```
Use:
```c
int func(a, b, c, d, e) char c, *d; { ... }
```


# Variable starting with 1
In many cases, it is useful to have a variable that starts with the value `1`. In holes that have no arguments, `argc` is a perfect fit for this.

Instead of:
```c
a=1;main(){...}
```
Use:
```c
main(a){...}
```

# Writing character constants as integers
`char` values may be implicitly converted to and from numeric types, with the character's ASCII value representing its numeric value. This can save a single byte on character constants with an ASCII value below 100.

Instead of:
```c
char a = 'a', b = 'b', c = 'c';
```
Use:
```c
char a = 97, b = 98, c = 99;
```

# Newlines in strings
The C compiler used on code.golf, [tcc](https://bellard.org/tcc/), allows newlines in strings.

Instead of:
```c
printf("%d\n",n);
```
Use:
```c
printf("%d
",n);
```

# Omitting the `return` keyword
Sometimes, you can omit the `return` keyword in a function and still have it return the correct value, so it's worth testing whether you can do so.

For example, consider this code:
```c
add(a,b){a+b;}
main()
{
    printf("%d\n", add(4, 5));
}
```

Even though the `return` keyword has been omitted in the `add` function, this program still prints `9`. The `return` in `main` can be avoided.

There is another option in some circumstances where this wouldn't normally work. In the following example removing the `return b;` causes it to always return `-1`, as `n` has been evaluated more recently than `b`.
```c
pow(b,n){
	int b_copy=b;
	for(;n--;)b*=b_copy;
	return b;
}
main(){
	printf("%i", pow(3,3));
}
```
However the following will correctly return `b`:
```c
pow(b,n){
	int b_copy=b;
	for(;n--;)b*=b_copy;
	b=b;
}
main(){
	printf("%i", pow(3,3));
}
```

# Example: print all arguments
- K&R-style syntax is used to declare the type of `v`, while leaving `c` as implicit int
- `v` is declared as `int**` instead of `char**`. This works fine as long as we never index `*v` or perform arithmetic on it
- The for loop is infinite and the program terminates when puts tries to read the null pointer past the end of `v`
```c
main(c,v)int**v;{for(;;)puts(*++v);}
```

# print substrings with `printf`
You can print a substring with `printf` in at least two ways:
* Dynamically, by adding a parameter with the number of characters, and after that the string to be cut.
* Or statically, with the number of characters to cut, embedded in the format string.

The example prints out "'test'" twice:
```c
main()
{
    char data[]="This is a test value!";
    printf("'%.*s'", 4, &data[10]); //dynamic cut out
    puts("");
    printf("'%.4s'", &data[10]); //static cut out
}
```

# Comparisons
## Replace logical `&&` by bitwise `&`
Replacing `&&` by `&` does not work in every case, but it can save one character.

Instead of:
```c
if(a&&b)
```
Use:
```c
if(a&b)
```

## Conditional/Ternary operator
Instead of:
```c
if(a==3)puts("foo!");
```
Use:
```c
a==3?puts("foo!"):0;
```
Even higher savings can be achieved, when the else-path is required.

Instead of:
```c
if(a==3)
    puts("foo!");
else
    puts("bar!");
```
Use:
```c
a==3?puts("foo!"):puts("bar!");
```
To improve the example even further: you can also move the conditional into a function call.

Instead of:
```c
a==3?puts("foo!"):puts("bar!");
```
Use:
```c
puts(a==3?"foo!":"bar!");
```

## Equality vs. subtraction
Instead of:
```c
puts(a==3?"foo!":"bar!");
```
Use either one of:
```c
puts(a-3?"bar!":"foo!");
puts(a^3?"bar!":"foo!");
```

# Commas vs. curly braces
Curly braces can often be omitted, by concatenating commands together by replacing semicolons with commas.

Instead of:
```c
if(a==123)
{
    x=2;
    Foo();
}
```
Use:
```c
if(a==123)x=2,Foo();
```

# Create an infinite loop
Instead of:
```c
while(1)
```
Use:
```c
for(;;)
```

# Wide character strings

String literals with an `L` prefix are wide character strings that can contain Unicode characters beyond ASCII. They create a zero-terminated, static `wchar_t` array holding code points up to `0x10ffff`. `wchar_t` is typedef'd to `int` on most Unix platforms.

```c
// Prints the numbers 50, 100, 500, 1000.
i;main(){for(;i<4;i++)printf("%d\n",L"2dǴϨ"[i]);}
```

A single wide character can also be used to store a two-character ASCII string using the little-endian memory representation of a 32-bit int. This is mainly useful when golfing for Unicode chars.

```c
// Prints the strings "th", "st", "nd", "rd".
i;main(){for(;i<4;i++)printf("%s\n",L"桴瑳摮摲"+i);}
```

In rare occasions, a three-character string can be stored in a single wide character.

```c
printf("%d\n",v); // ASCII 25 64 0a
printf(L"򦐥",v); // Unicode code point U+A6425
```

One way to print a single widechar is built in to `printf` as the `%C` format specifier (`%lc` for "long char" should be preferred in practical code). It requires a locale, so use `setlocale(6)` somewhere earlier in the program (`LC_ALL` as defined in `limits.h` should be preferred over `6` in practical code).

```c
// print a spade card given by its index
printSpade(i){printf("%C",L"🂡🂢🂣🂤🂥🂦🂧🂨🂩🂪🂫🂭🂮"[i]);}
// print "🂭🂡"
main(){setlocale(6);printSpade(11);printSpade(0);}
```

# Declare library functions directly

Standard library functions can be used without declaration, but this implies that the function returns an `int`. To use other, incompatible return types, the function must be declared. Since a function declared with an empty parameter list can be called with arbitrary arguments, it's often shorter to declare the function directly instead of including a header file.

```c
long atol();
// vs
#include<stdlib.h>

double pow();
// vs
#include<math.h>
```

Function declarations can also be combined with variable declarations.

```c
double pow(),x,y,z;
long atol(),i,j;
```

# Useful return values of standard library functions

The `printf` function returns the amount of characters written. This value can be controlled quite freely, and it may have surprisingly many use cases.
```c
a%=printf("%30d",a); // The return value is 30.
printf("%d",a),a%=30;
```
Instead of:
```c
for(int i=0;i<100;printf("%d\n",++i));
```

Use:
```c
for(int i=0;printf("%d\n",++i)<4;);
```
Note that the output `"100\n"` is 4 characters.

The `puts` function returns a nonnegative value on success, but on the code.golf platform the value appears to always be zero.

Instead of:
```c
i=0;x||puts("Apple");
```

Use:
```c
i=x||puts("Apple");
```

The `putchar` function returns the ascii value of the printed character. This can be utilized for example, when your program control depends on the output newlines.

```c
putchar(!x?y++,10:x);
y+=10/putchar(x?:10);
```