See the [online interpreter](https://staxlang.xyz/) and the [docs](https://github.com/tomtheisen/stax/tree/master/docs#stax).

## Misc
* You can use `` |` `` as debug to see the registers and stacks at any point in the program (sent to stderr).

* Most operators that take in a block can implicitly end (terminate) it.
```stax
{...}m
{...m
```
* And if these terminating operators aren't passed a block, then they take in everything after it, as the block.
```stax
{...m
m...
```
* Splitting an input string like "1 45 34" and mapping them to integers.
```stax
j{e}m
j{em
eLr          # Only works if there is nothing else on either stack
             # (L consumes everything on both stacks) 
```
* Null bytes get printed as spaces.

## Packing

### Packed Stax
[Packed Stax](https://github.com/tomtheisen/stax/blob/master/docs/packed.md) can be used to save characters on any solution that uses the first 95 printable ASCII characters (32-126), by converting it to base 256. You can use the string literals packer in the [online interpreter's](https://staxlang.xyz/) tools section (F9) to convert any string to this 95 character constraint efficiently. The Packed Stax packer is also found in the tools section under Source.

Solutions that have the same number of bytes do not necessarily have the same number of characters when packed. This is due to the conversion from base 95 to base 256 falling on either side of a character (byte) boundary, because the ASCII values of your "most significant" characters are higher/lower than the other solution. The "most significant" characters are the last characters (with the last character being _the_ most significant). You can use that information to "leak" an upper/lower bound for the last character of a solution, if you know the bytes of the original solution and the characters of the packed solution. This table shows the last character boundaries for the first 30 bytes.
                                                                                                  
| bytes | chars | crossing boundary |
|---:|---:   |:---:                |
| 2  | 1/2   | <code>!</code>      |
| 3  | 2/3   | <code>#</code>      |
| 4  | 3/4   | <code>)</code>      |
| 5  | 4/5   | <code>:</code>      |
| 6  | 5/6   | <code>g</code>      |
| 8  | 6/7   | <code>&quot;</code> |
| 9  | 7/8   | <code>%</code>      |
| 10 | 8/9   | <code>.</code>      |
| 11 | 9/10  | <code>G</code>      |
| 13 | 10/11 | <code>!</code>      |
| 14 | 11/12 | <code>#</code>      |
| 15 | 12/13 | <code>(</code>      |
| 16 | 13/14 | <code>5</code>      |
| 17 | 14/15 | <code>Z</code>      |
| 19 | 15/16 | <code>!</code>      |
| 20 | 16/17 | <code>$</code>      |
| 21 | 17/18 | <code>,</code>      |
| 22 | 18/19 | <code>@</code>      |
| 23 | 19/20 | <code>x</code>      |
| 25 | 20/21 | <code>&quot;</code> |
| 26 | 21/22 | <code>&amp;</code>  |
| 27 | 22/23 | <code>2</code>      |
| 28 | 23/24 | <code>P</code>      |
| 30 | 24/25 | <code>!</code>      |



### A `3:1` packer
 
<details>
<summary>Spoiler</summary>

Your code must be printable ASCII (the same constraint as Packed Stax).

The overhead is 13 characters so your uncompressed code must be at least 27-29 bytes to get a benefit over Packed Stax (the range is due to the crossing boundaries from Packed Stax).

Stax special cases programs that start with `m`, `f` or `F`, and implicitly calls `L`. So for source code starting with either of these, you must prepend `L` like `"Lm..."` before compressing.
### Decompressor

```stax
"..."{96|EVps@ml
```

### Compressor (python)

```python
code = "..."
out = ""
for i in range(0, len(code), 3):
    v = 0
    for c in code[i:i+3]:
        idx = ord(c) - 32
        # Prevents getting a null byte or similar from 3 spaces
        # since @ is modularised 95 == 0 
        digit = 95 if idx == 0 else idx
        v = v * 96 + digit
    out += chr(v)

print('"' + out + '"' + "{96|EVps@ml")
```



</details>