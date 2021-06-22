# Boilerplate

The shortest Java boilerplate (valid program) is

```java
interface I{static void main(String[]a){}}
```

## The `var` data type

Defining a type with `var` is often shorter. Note that multiple assignment is not possible with this method.

```java
String s="foo";
// vs
var s="foo";
```

## Unicode constants

This can save 1 to 2 bytes on char scoring. If you need a large integer constant between `0` and `65535` (inclusive), it may help to use a char literal instead:

```java
var n=30000;
// vs
var n='田';