# Boilerplate

The shortest Java boilerplate (valid program) is

```java
void main(){}
```

# The `var` data type

Defining a type with `var` is often shorter. Note that multiple assignment is not possible with this method.

```java
String s="foo";
// vs
var s="foo";
```

# Unicode constants

This can save 1 to 2 characters on char scoring. If you need a large integer constant between `1000` and `65535` (inclusive), it may help to use a char literal instead of a number:

```java
var n=30000;
// vs
var n='田';
```

# Scientific Notation

This can save a few chars when using large numbers that end in zeros

```java
var n=30000;
// vs
var n=3e4;
```

# Loop `n` times

Compare these two ways of looping `n` times. The latter is 2 bytes shorter.

```java
void main(){for(var m:new int[n])f();}
// vs
void main(){for(int i=0;i++<n;)f();}
```