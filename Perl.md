### Perl 4 Package Separator

Instead of
```perl
utf8::decode $foo
```

Use
```perl
utf8'decode $foo
```

### Chained comparison evaluation

In Perl v5.32+, comparisons chain such that something like `$a < $b < $c` evaluates as `$a < $b && $b < $c`. This means you can often shorten a conditional call to `say`:

```perl
$_>1&&say
$_>1>say
```

### Variable reset

Several variables can be reset via various means:

```perl
$.=5;<>;say$.    # 0 if there is nothing on STDIN
$@=5;eval;say$@  # ''
$!=5;-A;say 0+$! # 2
```

### Glob assignment

In modern Perls you can't assign to a numeric variable greater than 0:

```perl
${0}=1;say$0 # OK
${1}=1;say$1 # Not OK (Modification of a read-only value)
```

But you can use a glob to bypass this:

```perl
*{1}=\1;say$1 # OK
```

### Thelen's device

`\` forces autovivication:

```perl
$a{5}++;say 0+%a # 1
\$b{5};say 0+%b  # 1
```

You can use this, for example, to count unique values in a set:

```perl
\%a{1,1,2,4,2,4,4,2};say 0+%a # 3
```

### Using `$0`

Sometimes `$0` can be used as a useful store for when some condition is true or false.

Consider this solution to [Sum of Divisors for OCaml Golf Competition](http://golf.shinh.org/p.rb?Sum+of+Divisors+for+OCaml+Golf+Competition):

```perl
#!perl -p
$'%$_ or$s+=$_ for//..($s=$_)/2;s/$/: $s/
```

This can be golfed a byte by storing the sum in `$0`:

```perl
#!perl -p
map${$'%-$_}+=$_,//..($0=$_)/2;s/$/: $0/
```

# Packers

## 2:1

<details>
<summary>Spoiler</summary>

```perl
c="""CODE"""
print("eval pack'S*',unpack' U*','"+(c+" "*(len(c.encode())%2)).encode().decode("u16")+"'")
```
[TIO Link](https://tio.run/##K6gsycjPM/7/P9k2vyA1T8NAU68oNTFFQ5OroCgzr0RDKbUsMUehIDE5Wz1YS12nNA/MVAgFstWVtDWStZUUlLQ0coA6k/VS85LzU1I1NDVVjTQ14Ty9lFQwQ6nU0ExJU1tJXUnz/3@w4Qpm5gA)
</details>