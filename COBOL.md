### Printing

Here's the shortest way to print a string:

```cobol
program-id.e.procedure division.stop"Hello!"
```

### Usages with implicit type

Some `USAGE`s in COBOL carry implicit data types:
* `index` → binary-int signed, a.k.a. `pic S9(9) comp`
* `float` → float32, a.k.a. `comp-1`
* `double` → float64, a.k.a. `comp-2`

Additionally, floating point types do not display with leading zeros:

```cobol
program-id.X.
data division.
local-storage section.
1 i index value 1.
1 j float value 2.
1 k double value 99
procedure division.
display i
display j
display k
```

```
+000000001
2
99
```

---
### Using array indices to declare variables

If you have an array defined, integer values can be declared as an index to that array.

For example, this (43 chars):
```cobol
1 a pic 99 occurs 20.
1 i index.
1 j index.
```

becomes this (33 chars):
```cobol
1 a pic 99 occurs 20 indexed i j.
```

All indices declared in this way will additionally be pre-initialized to 1. A single array can have up to 12 indices, according to the documentation.

---
### Declaring multiple arrays at once

If you have two arrays which are or could be the same length, you can declare them both as members of a recurring struct.

For example, this (44 chars):
```cobol
1 a pic 99 occurs 20.
1 b pic 999 occurs 20.
```

becomes this (37 chars):
```cobol
1 occurs 20. 2 a pic 99. 2 b pic 999.
```

`a(8)` would then be accessing the `a` of the eighth item, rather than the eighth item of `a`.

---
### Inherited usage

If you have multiple variables with the same usage, these can all be declared as part of a single structure.

For example, this (32 chars):
```cobol
1 a float.
1 b float.
1 c float.
```

becomes this (23 chars):
```cobol
1 float. 2 a. 2 b. 2 c.
```

This will work for `index`, `float`, and `double` usages, but will not work for something like `pic 9(9)`, because the implied usage (`display`) requires a `pic` clause.

---
### Omitting whitespace around numbers

Sometimes, whitespace that surrounds a numeric literal can be omitted.

If to add or subtract a variable,

```cobol
add -1 to n.
add 1 to n.
```

can become:

```cobol
add -1to n.
add+1to n.
```

This trick can also work to remove the whitespace between two consecutive statements.

For example, this (20 chars):
```cobol
set i to 1 add+1to n
```

becomes this (19 chars):
```cobol
set i to+1add+1to n
```

---
### Accept from command-line

Typically, you would use `accept s from argument-value` to read the arguments in turn. However, you can also read all arguments at once, space separated, using `accept s from command-line`. For problems with only a single argument, this is an easy two byte reduction.

Or if the arguments have a known fixed length, this can also be used to read them all at once into an array. For example, if you need to read 20 arguments that all have length 10:

```cobol
program-id.X.
data division.
local-storage section.
1 s. 2 a pic x(11) occurs 20
procedure division.
accept s from command-line
display a(1)
```

The array elements will need to be made one character longer (11 in this case) to accommodate for the trailing space.

---
### Replace

The replace preprocessor directive performs one or more global string substitutions on your source code before executing it.

For example,
```cobol
program-id.p.
procedure division.
display"a"
display"b"
display"c"
```
is equivalent to
```cobol
replace ==!==by==display==.
program-id.p.
procedure division.
!"a"
!"b"
!"c"
```
This is similar to functionality provided by C's `#define`, but there is some unique behavior:
```cobol
replace ==@==by==pro==.
@gram-id.p.
@cedure division.
display 1
```

---
### Using ```GO TO``` instead of ```PERFORM VARYING```

Although ```PERFORM VARYING``` is the idiomatic way to implement loops in COBOL, sometimes using a ```GO TO``` can result in shorter code.

Two main reasons:

* ```PERFORM VARYING``` requires an explicit ```END-PERFORM```.

* Inside a ```PERFORM VARYING``` loop, every ```IF``` must also be explicitly closed with ```END-IF```.
By contrast, when using labels and ```GO TO```, you can still terminate an ```IF``` with a period (```.```), which is shorter.

```GO TO``` can even be abbreviated as ```GO```, saving three characters.

For example, with ```PERFORM VARYING```:
```cobol
PERFORM VARYING I FROM 1 BY 1 UNTIL I>10
IF I=5
DISPLAY"Five"
END-IF
DISPLAY I
END-PERFORM
```
Using ```GO``` is shorter, because it avoids both ```END-PERFORM``` and ```END-IF```:
```cobol
MOVE 1 TO I
.A.IF I=5
DISPLAY"Five".
DISPLAY I
ADD 1 TO I
IF I<11 GO A.
```

---
### Other Features
- Display without a newline - `display"Hello, "no advancing.display"World!"`
- Split string - `unstring str delimited by"/"into a b`
- Empty string literal - an empty string literal will be interpreted as a single space - `display x" "y` -> `display x""y`