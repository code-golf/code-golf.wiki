### Usages with implicit type

Some `USAGE`s in COBOL carry implicit data types:
* `index` → binary-int signed, a.k.a. `pic S9(9) comp`
* `float` → float32, a.k.a. `comp-1`
* `double` → float64, a.k.a. `comp-2`

Additionally, floating point types do not display with leading zeros:

```COBOL
program-id.X.
data division.
local-storage section.
1 i index value 1.
1 j float value 2.
1 k double value 99.
procedure division.
display i
display j
display k.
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