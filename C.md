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