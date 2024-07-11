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

## `outer` function
[`outer`](https://www.rdocumentation.org/packages/base/versions/3.6.2/topics/outer) is a fairly strong function. It takes the two arrays and applies a vectorized function. It acts like Julia's array manipulation feature:
```julia
x=1:3
println(x*x')

# [1 2 3; 2 4 6; 3 6 9]
```
In R:
```R
x=1:3
write(outer(x,x,"*"),1)

# 1 2 3 2 4 6 3 6 9
```
You can place any operator or function (with quotes around it) in the third argument for `outer`.

`outer(X,Y,"*")` can also be rewritten as:
```R
X%*%t(Y)           # %*% is matrix vector multiplication
```
Or even better:
```
X%o%Y
```

## Random Tips
- Use `<-` instead of `=` to remove brackets, so `while(x<-...)` instead of `while((x=...))`
- Use `sum(v|1)` to get the length of a vector instead of `length(x)`
- Use `tail(x,1)` instead of `x[length(x)]` to obtain the last element of a vector
- Use `"if"` in `"if"(x<y,7,9)` instead of `if(x<y)7 else 9`
- Use `el` to extract an item from a list with `strsplit`, so `el(strsplit(x,""))` instead of `strsplit(x,"")[[1]]`