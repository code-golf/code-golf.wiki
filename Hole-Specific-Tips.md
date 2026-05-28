# This page contains spoilers!

You might have more fun figuring out some of these tricks yourself.

I tried to catalogue only the "open secrets" that tend to come up on Discord.

<details>
<summary>12 Days of Christmas</summary>

* The reason Lisp is so short is it has English formatting for numbers built-in (like `Twelve`).
* You'll have to compress the text to win in many languages.

</details>

<details><summary>brainfuck</summary>

* You don't have to skip the first argument if it's `--` in your language: that's a perfectly fine brainfuck program producing no output.
* If your language has `eval`, that's probably the way to go.

</details>

<details>
<summary>Catalan's Constant</summary>

* **1/1 − 1/3² + 1/5² − 1/7² + 1/9² …** converges so slowly that it's useless for this problem.
* You'll have to look around the internet for a faster approach (or do a lot of math) :)

</details>

<details><summary>Collatz</summary>

* You can try a "zero-based" instead of "one-based" procedure instead: modify the formula so that instead of **10 → 5 → 16 → 8 → 4 → 2 → 1** you compute **9 → 4 → 15 → 7 → 3 → 1 → 0** (everything offset down by one). The stopping times are the same, but the loop bounds and halt check might be shorter.

</details>

<details><summary>CSS Colors</summary>

* `args` is always a complete permutation of all possible inputs.
* So you can use `arg => sorted(args).index(arg)` as a perfect hash function.
* Unfortunately this trick doesn't apply to other holes (anymore) 

</details>

<details><summary>Emirp Numbers</summary>

* There are only 36 numbers to print, so hardcoding them might work.

</details>

<details>
<summary>Evil Numbers, Odious Numbers</summary>

* Always exactly one of `{2n, 2n+1}` is evil (and the other is odious), so you can hardcode 25 bits.
* OK, here are some [bigger spoilers](https://codegolf.stackexchange.com/questions/144017/how-on-earth-did-llhuii-output-the-evil-numbers-in-42-bytes-of-python).

</details>

<details><summary>Fibonacci</summary>

* There is something shorter than `t=a;a=b;b+=t;` (you can avoid a temp variable in any language).

</details>

<details>
<summary>Happy Numbers</summary>

* There are only 32 numbers to print, and they all fit in a byte, so you can try a "hardcode" approach.

</details>

<details>
<summary>ISBN</summary>

* **− 10a − 9b − 8c − … − 2i (mod 11)** is just **a + 2b + 3c + … + 9i (mod 11)**.

</details>

<details><summary>Lucky Tickets</summary>

* [OEIS A163269](https://oeis.org/A163269)
* [OEIS A077042](https://oeis.org/A077042)

You don't need advanced mathematics to solve this in an efficient way. You can create an efficient algorithm to solve it from first principles and it can be fun to find it yourself. But if you are out of ideas and really want a spoiler, see the following Python code.

```python
def lucky_tickets(digits, base):
    """
    You are given an even number of digits and a base.
    The problem is to determine how many integers exist with the given number of digits in the
    given base, where the sum of the first half of the digits is the same as the sum of the second
    half of the digits. This is called the number of lucky tickets.
    """
    half_digits = digits//2

    # Compute the maximum sum of each group of half of the digits.
    max_sum = half_digits * (base - 1)

    # Determine number of times each sum occurs for each group of half of the digits.
    empty_sum_counts = [0] * (max_sum + 1)
    sum_counts = empty_sum_counts.copy()

    # Each of the digits 0 through base - 1 occurs once in the first digit.
    sum_counts[:base] = [1] * base

    # For each additional digit.
    for d in range(1, half_digits):
        # previous_counts is the sum_counts for all numbers consisting of fewer digits.
        previous_counts = sum_counts
        # Start with an array of zeros.
        sum_counts = empty_sum_counts.copy()
        # For each digit b in our base that will contribute to the sum.
        for b in range(base):
            for i in range(d * (base - 1) + 1):
                # Add occurrences of the sum i + b using occurrences of the
                # sum i using only the previous digits.
                sum_counts[i + b] += previous_counts[i]

    # Sum the squares of the counts for each sum of digits in a group.
    # Imagine going through all possible sums of digits in a group.
    # Say that the sum s occurs x = counts[s] times for each group
    # of half of the digits. For each of the x occurrences in the first group,
    # there are x occurrences of that sum in the second group, so add x * x instances
    # where the sum of the two digit groups is the same.
    # The total is the number of lucky tickets.
    return sum(x*x for x in sum_counts)
```

</details>

<details>
<summary>Mahjong</summary>

* There's a way to compute the correct melds without trying every combination.
* OK, here are some [bigger spoilers](https://codegolf.stackexchange.com/a/265513/78410).

</details>

<details>
<summary>Mahjong, Musical Chords, Poker, QR Decoder, Star Wars Opening Crawl, Ten Pin Bowling</summary>

* See the [reference implementations](https://github.com/lynn/code-notgolf) (in python), if you don't know where to start.

</details>

<details>
<summary>N Queens</summary>

* There are no solutions to the N queens problem for boards of size 2 or 3. You may be able to simplify your solution by removing the constraint that the board size be at least 4.

</details>

<details>
<summary>Niven Numbers</summary>

* There is a shorter formula for two-digit numbers, that also happens to work for 100.

</details>

<details>
<summary>Pernicious Numbers</summary>

* Forget primality: you only have to worry about popcount = 2, 3, or 5.
* In other words, popcount ≠ 1 (mod 3).
* There is a _really_ short magic formula, using a bitwise operator.

</details>

<details>
<summary>Prime Numbers</summary>

* https://en.wikipedia.org/wiki/Primality_test
* A fun bit of history: https://en.wikipedia.org/wiki/Chinese_hypothesis

</details>

<details>
<summary>Proximity Grid</summary>

* [OEIS A331968](https://oeis.org/A331968)

</details>
<details>
<summary>Proximity Grid, Reversi</summary>

* If your language supports it, using a regex replace of some kind is the way to go.

</details>
<details>
<summary>Quine</summary>

* In some compiled langs you can (sadly) read the source file from `/tmp/code.abc`.

</details>
<details>
<summary>Rijndael S-box</summary>

* Assembly has a builtin. Sometimes this builtin can be accessed from other languages too.

</details>
<details>
<summary>Ten-Pin Bowling</summary>

* If your language supports it, try to use some kind of advanced regex to help with scoring.

</details>

<details><summary>United States</summary>

* Try to create some kind of a hash table or an advanced regex.

</details>

<details><summary>Vampire Numbers</summary>

* Checking all the numbers will likely time out. Try to find a shortcut, or approach the problem from the opposite direction.

</details>

<details>
<summary>λ, π, τ…</summary>

* If your language has bignums, then usually you want to compute `floor(10^1000 * π)` and then print that but with a decimal point squeezed in.
* See [primo's answer](https://stackoverflow.com/a/66504981/257418) to a question about how to calculate Conway's constant.

</details>


