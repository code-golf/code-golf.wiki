[Tips for golfing in D2](https://codegolf.stackexchange.com/questions/74359/tips-for-golfing-in-d2)

# Function calls
```d
// use
i.writeln;
// or
writeln=i;
// instead of
writeln(i);


// use
a.writeln=b;
// instead of
writeln(a,b);


// use
writeln;
// instead of
writeln();
```

# Conditions
Use the ternary operator (`?:`) or `&&`/`||`:
```d
if(i>0)i.write;
if(i)i.write;
i?i.write:0;
i&&i.write;
```

# `auto` keyword
```d
string s="foo";
auto s="foo";
```

# Terminating by error

If your program terminates by error, you can replace `void main` with `int main`. For example, the shortest way to loop over args:
```d
import std;int main(string[]a){for(int i;;)a[++i].writeln;}
```