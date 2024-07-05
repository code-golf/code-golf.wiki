- [Tips for golfing in brainfuck](https://codegolf.stackexchange.com/questions/12973/tips-for-golfing-in-brainfuck)

Python script to generate Brainfuck that prints strings with multi-byte characters:
```python
string = "Hi 😊"

for b in bytes(string, 'utf-8'):
 print(b)
 print("+" * b + ".>")
```

A shorter one for bytes that are close to each other
```python
string = "Hi 😊"

last = 0
for b in bytes(string, 'utf-8'):
 diff = b-last
 last = b
 print("-+"[diff>0] * abs(diff) + ".")
```

## Constants
- [Brainfuck constants](https://esolangs.org/wiki/Brainfuck_constants) is a list of the shortest programs to generate specific values.
- If you need multiple constants, try to generate them with a single loop
- Make use of the cell wrapping