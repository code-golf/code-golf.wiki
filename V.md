- [Tips for code golfing in Vlang](https://codegolf.stackexchange.com/questions/226664/tips-for-code-golfing-in-vlang)
- [V documentation](https://docs.vlang.io/introduction.html)
- [Modules documentation](https://modules.vlang.io/index.html)


## Basic tips
- Arrays can be initialized by accessing the `index` variable: `a:=[]int{len:10,init:index}`
- Strings can contain unescaped newlines
- `"${a}"` is shorter than `a.str()`