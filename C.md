# BSS section
Variables and arrays declared in the global scope of a program (that is, outside of a function) are initialized to 0.

Instead of:
```c
int main()
{
    int a = 0, b = 0, c = 0;
    ...
}
```
Use:
```c
int a, b, c;
int main() { ... }
```

# Omitting the `int` keyword
Declarations in the global scope and in function parameters implicitly default to an `int` type, meaning the keyword may be dropped in these cases.

Instead of:
```c
int a, b, c;
int main(int argc) { ... }
```
Use:
```c
a, b, c;
main(argc) { ... }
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
int main()
{
    int a = 1;
    ...
}
```
Use:
```c
int main(int a) { ... }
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
#include <stdio.h>
int add(int a, int b) { a + b; }
int main(void)
{
    printf("%d\n", add(4, 5));
    return 0;
}
```

Even though the `return` keyword has been omitted in the `add` function, this program still prints `9`. However, if you omit it from the `main` function, you get `exit status 2`.

# Example: print all arguments
- K&R-style syntax is used to declare the type of `v`, while leaving `c` as implicit int
- `v` is declared as `int**` instead of `char**`. This works fine as long as we never index `*v` or perform arithmetic on it
- The for loop is infinite and the program terminates when puts tries to read the null pointer past the end of `v`
```c
main(c,v)int**v;{for(;;)puts(*++v);}
```