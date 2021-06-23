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