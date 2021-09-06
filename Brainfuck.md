Python script for outputting utf-8 characters (Just Confused#3033)
```py
string = "😊"

for b in bytes(string,'utf-8'):
 print(b)
 print("+" * b + ".[-]")
```