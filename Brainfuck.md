Python script that generates Brainfuck for printing strings with multi-byte characters:
```py
string = "Hi 😊"

for b in bytes(string, 'utf-8'):
 print(b)
 print("[-]" + "+" * b + ".")
```