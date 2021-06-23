# Boolean Access
Instead of:
```python
a if condition else b
```
Use:
```python
[b,a][condition]
```
Only works if a and b can both be safely evaluated, regardless of which one is picked

# Short Circuiting ```==```
```python
if f(x)>1:print(x)
```
can be rewritten implementing the short circuit:
```python
f(x)>1==print(x)
```
# Print list separated by `\n`

AFAIK, the shortest way to print a list (or any iterator) with each element on a newline is:

```python
*map(print,L),
```

Some longer alternatives include:

```python
[*map(print,L)]
*_,=map(print,L)
0in map(print,L)
print(*L,sep='\n')
for x in L:print(x)
```