# Broadcasting
You can use the broadcast operator + pipe operator to save parentheses.
`(x->x^2+1).([1,2,3])` => `[1,2,3].|>x->x^2+1`