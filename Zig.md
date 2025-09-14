# Printing

Here is the shortest way to print a string

```zig
_=&@import("std").posix.write(1,"Hello!");
```

***
~~And the shortest way to print anything that isn't a string.~~
io.getStdOut() has been removed in the latest revision of zig. 
If you know the new optimal solution, please replace this section using the edit button in the top right.
```zig
// _=&@import("std").io.getStdOut().writer().print("{}",.{12345});
```
Note that the string printer, `posix.write`, takes a number as its first argument. If the number is 2, it prints to stderr, which code.golf ignores, so this can be used for conditional printing. Passing any number other than 1 or 2 crashes the program.

# Variable declarations
When declaring more than one variable of the same type, it is often good to avoid declaring the type each time.
```zig
var a:u8=0;var b:u8=0;
```
vs.
```zig
var a:u8=0;var b=a;
```

# Usize
Don't declare a variable as `usize`, `u64` is the same thing
```zig
var x:usize=0;
var x:u64=0;
```
***
