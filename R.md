[Check out R Golfing Tips](https://codegolf.stackexchange.com/q/4024/109916)

## Builtins

R, as a statistical language, has tons of builtins and functions that are very useful when golfing. Here are some of them:

```R
seq
diff
rle                # Run Length Encoding
embed
gl                 # Generate factors by specifying the pattern of their levels
letters            # 'a','b','c'...
LETTERS            # 'A','B','C'...
month.abb          # 'Jan','Feb','Mar'...
month.name         # 'January','February','March'...
T                  # TRUE
F                  # FALSE
```

`T` and `F` are very powerful because you don't need to initialize a variable to 1 or 0 at the start of your code.

## Aliases

We can define short aliases for functions using backticks for two arguments using primitive operators:
```R
`+`=paste
x+y                # paste(x,y)
```
(There is a way to define a short alias for functions with 3 or more arguments)

## Coercion

Some examples of using coercion to avoid using long functions:
```R
as.integer("19")
("19":1)[1]
el("19":1)

as.character(19)
paste(19)
```