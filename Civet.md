- [Civet Reference](https://civet.dev/reference)
- [Civet Cheatsheet](https://civet.dev/cheatsheet)

The tricks from the [JS wiki](./JavaScript) apply to Civet as well.

## Special variables

### `#` 

`#` by itself is an alias to `this.length`. It's useful as 1-byte way to get `undefined`, as well as a loop variable (as explained below).

`#` is more generally a shortcut to `.length`
```civet
string#
array#
//instead of
string.length
array.length
```

### `&` and `.`

`&` and `.` can be used as argument placeholders, allowing short syntax for creating functions. They differ in that `.` lifts outside a function call while `&` does not.

```civet
[99..1].map console.log .," beers on the wall"
[99..1].map &+" beers on the wall"

[99..1].map console.log &," beers on the wall" //Doesn't work
[99..1].map .+" beers on the wall" //Doesn't work
```

## Chars golfing

### Operators
There are [Unicode alternatives](https://civet.dev/reference#unicode-operators) for many operators. Perhaps `∈\∉` could be useful even in bytes scoring.

### Packing
`eval` runs JavaScript code, not Civet code. So, you can use a JS packer. Note that the unpacker can be shortened a few bytes by removing parentheses:
```civet
eval unescape escape`PACKED_CODE`.replace /u../g,''
```