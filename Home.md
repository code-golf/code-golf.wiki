Welcome to the Code Golf wiki!

This is a community-curated collection of tips, tricks, suggestions, and reference information for golfing in the many languages and holes on code.golf.

- Language-agnostic tips for the beginner golfer are collected below; you might also check out [other golfing sites](//code.golf/wiki/other-sites) for additional resources and holes to practice on.
- Tips for certain puzzling or challenging holes can be found on the [hole-specific tips](//code.golf/wiki/hole-specific-tips) page.
- The constant holes (*e*, π, √2, etc.) utilize [spigot algorithms](//code.golf/wiki/spigot-algorithms) in many languages.
- Each language has its own page for commonly known tricks and strategies, linked in the sidebar.
- Most holes have external links at the bottom of the description that can provide more insight into a possible approach.

If you'd like to contribute to or tidy up a page, head over to the [GitHub wiki](//github.com/code-golf/code-golf/wiki) to make edits. The links in the upper right of each page will also take you there.

Please aim to contribute tips which are generally applicable, with sufficient detail and explanation for a new golfer to see how it might be used. You are under no obligation to divulge your more precious secrets, but if many golfers have found a trick, it may be worth adding here.

## General Tips

* Remove comments, as they won't be removed for you.
* Remove as much whitespace as possible; your language's parser may surprise you in what it can handle!
* Remove trailing semicolons where possible, as they can be omitted in many languages.
* Many languages can avoid verbose `if` statements. Alternatives include
  * Short-circuiting operators, such as `&&` and `||` in C-family languages. `if(x>10)x++` → `x>10&&x++`
  * Ternary operator `?:` in C-family languages. `if(x>10)y=1;else y=2;` → `y=x>10?1:2`
  * Array lookups: `if x > 10: 1 else 2` → `[2,1][x>10]`
* Re-use variables (no matter how inappropriate it may seem!) to reduce code spent on initialization.
* Likewise, use short names for your variables and functions, including aliasing built-in functions you use often.
* Furthermore, your language may have "special variables" that can be exploited due to being preinitialized or having unique syntactic rules.
* In multiple languages, `~-x` and `-~x` can be used as alternatives to `x-1` and `x+1`. This saves no bytes on its own, but can save a pair of parentheses when used in a larger expression.
* Try replacing logical operators `&&` and/or `||` with bitwise operators `&` and/or `|`, respectively. There are many cases where it can save a byte for each replacement.
* Study your language's operator precedence so that you can remove as many parentheses as possible.
* In some languages, terminating your program by crashing is a valid strategy. Sometimes this is more efficient than exiting normally. However, this won't work if the language writes an error message to stdout.
* In some languages, the line break character `\n` in strings can be replaced with a real line break, potentially saving a byte.

## Strategies

* Regular expressions can be extremely powerful tools for string manipulation if your language supports them natively.
* Arbitrary precision integers, a.k.a. "BigInts", can be used like a list of digits in some base, which may prove shorter for certain computations. Mathematically speaking, a sequence $a_i$ can be held in a BigInt as $\sum_i a_i b^i$. Then, some [generating function](https://en.wikipedia.org/wiki/Generating_function#Ordinary_generating_functions) operations are easily available: addition of two sequences becomes `x+y`, convolution becomes `x*y`, shift becomes `x*b`, etc.
* Strings can also be used as a list of digits. Sometimes string operations (including regular expressions) are shorter than the equivalent list-of-numbers operations.
* Condensing two loops into one can be very useful, especially in languages with C-like loops (e.g. Java, PHP). You can look to [primo's PHP post](//codegolf.stackexchange.com/questions/2913/tips-for-golfing-in-php/158096#158096) on this for more information. This trick usually requires some creativity to make sure certain parts of your code only run when you want it to, which can be difficult when trying to only use one loop to save bytes.
* For looking up data, consider using an array (or string, if possible) indexed by a hash function. For example, if the problem requires the number `x` to map to a certain word, one could use something like `["golf","is","fun"][x*4%5%3]`. Finding the best hash function may require some combination of creativity and "brute force" (i.e., testing lots of stuff and see what works).
* Check out the tool [pysearch](https://github.com/lynn/pysearch). It does brute-force testing to find short Python expressions. It can be modified to be useful for other languages, too.
* Sometimes, a strategy or approach to a hole is seemingly at odds with your language's general paradigm or features. This *might* mean you need to try a new strategy, but it could also mean you're missing tricks for that language or hole. Building the intuition to tell the difference comes with time and practice, though it never hurts to give a new idea a try!

## Good introductory holes

Although the difficulty can vary a lot by language, these are some holes that are often a good starting place to build your skills. Don't be frustrated if you can't reach 1st place, though; even simple holes can have devious tricks that require experience to find.
* The [Tutorial](//code.golf/tutorial) provides practice with printing, looping, and accessing arguments. You can check your work against (some of) the top solutions [here](//code.golf/wiki/tutorial).
* [Fibonacci](//code.golf/fibonacci), [Niven Numbers](//code.golf/niven-numbers), and [Leap Years](//code.golf/leap-years) are easier numerical sequences.
* [Gray Code Encoder](//code.golf/gray-code-encoder) is an easier hole with input.
* [Fizz Buzz](//code.golf/fizz-buzz) has some simple math and string operations.
* The [most tied golds](//code.golf/rankings/medals/most-tied-golds/all/all/all) page contains holes with easier solutions, or solutions that are spoiled elsewhere on the internet. (Note that code.golf asks you don't share or spoil your solutions--this is a competitive golfing site).

## Maximizing your score

There are many ways to enjoy the problems on code.golf. Some people like to ["fill in the grid"](//code.golf/rankings/misc/solutions)--that is, solve every hole in every language--even if not all solutions are competitive. Others prefer to solve fewer holes but make every effort to find the [best solution](//code.golf/rankings/medals/all/all/all), perhaps focusing on one or just a few languages. And some people like to maximize their overall [leaderboard score](//code.golf/rankings/holes/all/all/bytes). 

The scoring system is described [here](//code.golf/about). The fastest way to accumulate points is to solve as many holes as possible, even if your solutions aren't that great. Once you've solved every hole in at least one language, further points require optimizing your solutions. The only way to get the full 1000 points for a hole is to find the shortest solution across all languages; check out the [language ranking list](//code.golf/rankings/langs/all/bytes) to see which languages tend to come out on top in this regard.

## AI usage

We are in the process of segregating human and AI-assisted scores to ensure fun and fair competition. If you use AI assistance or agents for your solutions, please mark your account as AI-assisted in the [settings](//code.golf/golfer/settings). Using AI only to answer general knowledge questions--not for shortening code--is okay and doesn't qualify as AI-assisted.