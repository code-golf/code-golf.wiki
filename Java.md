# Boilerplate

The shortest Java boilerplate (valid program) is

```java
interface I{static void main(String[]a){}}
```

## Use the `var` data type

Defining a type with `var` is often shorter. Note that multiple assignment is not possible with this method.

```java
String s="foo";
// vs
var s="foo";
```