Its preferred that golfers don't publicly post full solutions to most holes on this site, but the [Tutorial](https://code.golf/tutorial) hole is an exception. This page aims to share golf knowledge by hosting concise or interesting Tutorial solutions, with explanations where they would be helpful. 

<details><summary>05AB1E</summary>

<details><summary>77 bytes (sample solution)</summary>

```05AB1E
"Printing"
”Ÿ™,‚ï!”,

"Looping"
9ƒN,}

"Accessing arguments"
|»,}
```
</details>

</details>

<details><summary>><></summary>

<details><summary>286 bytes (sample solution)</summary>

```><>
\ printing
> "!dlroW ,olleH" ooooooooooooo ao 03.
  looping
> 0 v
    >:nao 1+ :9)?v
v               ~<
  accessing arguments
> i : ?!v : 0) ?v ~;
        a
        o       o
        ~
^       <       <

Arguments are available via STDIN,
each argument is NULL terminated.
x is a no-op.
```
</details>

</details>

<details><summary>ALGOL 68</summary>

<details><summary>193 bytes (sample solution)</summary>

```ALGOL 68
# Printing #
printf($"Hello, World!"l$);

# Looping #
FOR i FROM 0 TO 9 DO
    printf(($g(0)l$, i))
OD;

# Accessing arguments #
FOR i FROM 2 TO a68g argc DO
    printf(($gl$, a68g argv(i)))
OD
```
</details>

</details>

<details><summary>APL</summary>

<details><summary>141 bytes (sample solution)</summary>

```APL
⍝ Printing
⎕←'Hello, World!'

⍝ Looping
⎕IO←0
{⎕←⍵}¨⍳10

⍝ Accessing arguments
⎕←¨1↓2⎕NQ#'GetCommandLineArgs'
```
</details>

</details>

<details><summary>Arturo</summary>

<details><summary>123 bytes (sample solution)</summary>

```Arturo
; Printing
print "Hello, World!"

; Looping
loop 0..9 'i ->
    print i

; Accessing arguments
loop arg [a] [
    print a
]
```
</details>

</details>

<details><summary>Assembly</summary>

<details><summary>815 bytes (sample solution)</summary>

```Assembly
SYS_WRITE = 1
SYS_EXIT = 60
STDOUT_FILENO = 1

# Printing
.data
buffer: .string "Hello, World!\n"
bufferLen = . - buffer

.text
mov $SYS_WRITE, %eax
mov $STDOUT_FILENO, %edi
mov $buffer, %esi
mov $bufferLen, %edx
syscall

# Looping
.data
digit: .byte   '0', '\n'

.text
mov $10, %bl
numberLoop:
    mov $SYS_WRITE, %eax
    mov $STDOUT_FILENO, %edi
    mov $digit, %esi
    mov $2, %edx
    syscall

    incb (%rsi)
    dec %bl
    jnz numberLoop

# Accessing arguments
pop %rbx
pop %rax

argLoop:
    dec %rbx
    jz endArgLoop

    pop %rsi
    mov %rsi, %rdi

    mov $-1, %ecx
    xor %al, %al
    repnz scasb

    not %ecx
    movb $'\n', -1(%rsi, %rcx)

    mov %ecx, %edx
    mov $SYS_WRITE, %eax
    mov $STDOUT_FILENO, %edi
    syscall

    jmp argLoop
endArgLoop:

mov $SYS_EXIT, %eax
mov $0, %edi
syscall
```
</details>

</details>

<details><summary>AWK</summary>

<details><summary>439 bytes (sample solution)</summary>

```AWK
BEGIN {
    # Printing
    print("Hello, World!")

    # Looping
    for (i = 0; i < 10; i++) {
        print(i)
    }
}

# Arguments are available via STDIN in the form of records
# Each record is NULL terminated
# By default, AWK automatically performs actions on each record
{
    # $0 is the full record while $1-$NF accesses individual fields in the record,
    # where NF is the number of fields in the current record
    print($0)
}
```
</details>

</details>

<details><summary>Bash</summary>

<details><summary>133 bytes (sample solution)</summary>

```Bash
# Printing
echo Hello, World!

# Looping
for i in {0..9}; do
    echo $i;
done

# Accessing arguments
for arg; do
    echo $arg;
done
```
</details>

</details>

<details><summary>BASIC</summary>

<details><summary>176 bytes (sample solution)</summary>

```BASIC
' Printing
Print "Hello, World!"

' Looping
For i As UInteger = 0 To 9
    Print i
Next

' Accessing arguments
For i As Integer = 1 To __FB_ARGC__ - 1
    Print Command(i)
Next
```
</details>

</details>

<details><summary>Befunge</summary>

<details><summary>178 bytes (sample solution)</summary>

```Befunge
v Printing
> "!dlroW ,olleH" ck, v
v                   ,a<

v Looping
> 0 v            <
    >:.a, 1+ :9`!|
v               $<

v Accessing arguments
> #@~ :0`!#v_ ,
^        ,a<
```
</details>

</details>

<details><summary>Berry</summary>

<details><summary>135 bytes (sample solution)</summary>

```Berry
# Printing
print('Hello, World!')

# Looping
for i : 0 .. 9
    print(i)
end

# Accessing arguments
for a : _argv[1..]
    print(a)
end
```
</details>

</details>

<details><summary>BQN</summary>

<details><summary>100 bytes (sample solution)</summary>

```BQN
# Printing
•Out "Hello, World!"

# Looping
•Show ¨↕10

# Accessing arguments
•Out ¨•args
```
</details>

</details>

<details><summary>brainfuck</summary>

<details><summary>431 bytes (sample solution)</summary>

```brainfuck
>>Printing
+[-->-[>>+>-----<<]<--<---]>-.>>>+.>>..+++[.>]<<<<.+++.------.<<-.>>>>+.[<->-]<-.>

>>Looping
++++++++[>++++++<-]
++++++++++[>.+>++++++++++.[-]<<-]

>>Accessing arguments
,[
    [
        .[-],
    ]
    ++++++++++.
    [-],
]

Arguments are available via STDIN; each argument is NULL terminated;
Taking input after EOF leaves the cell unchanged; the tape is circular
with 65536 cells; and cells are 8 bit with wrapping;
```
</details>

</details>

<details><summary>C</summary>

<details><summary>276 bytes (sample solution)</summary>

```C
#include <stdio.h>

int main(int argc, char* argv[]) {
    // Printing
    puts("Hello, World!");

    // Looping
    for (int i = 0; i < 10; i++)
        printf("%d\n", i);

    // Accessing arguments
    for (int i = 1; i < argc; i++)
        puts(argv[i]);

    return 0;
}
```
</details>

</details>

<details><summary>C#</summary>

<details><summary>372 bytes (sample solution)</summary>

```C#
// Printing
Console.WriteLine("Hello, World!");

// Looping
for (int i = 0; i < 10; i++)
    Console.WriteLine(i);

// Accessing arguments
foreach (String arg in args)
    Console.WriteLine(arg);

// Implicit using directives for console applications are enabled.
// See: https://docs.microsoft.com/en-us/dotnet/core/tutorials/top-level-templates#implicit-using-directives
```
</details>

</details>

<details><summary>C++</summary>

<details><summary>410 bytes (sample solution)</summary>

```C++
#include <iostream>

int main(int argc, char* argv[]) {
    // Printing
    std::cout<<"Hello, World!"<<std::endl;

    // Looping
    for (int i = 0; i < 10; i++)
        std::cout<<i<<std::endl;

    // Accessing arguments
    for (int i = 1; i < argc; i++)
        std::cout<<argv[i]<<std::endl;

    return 0;
}

// Code is compiled with clang with -std=c++23
// See: https://clang.llvm.org/cxx_status.html
```
</details>

</details>

<details><summary>Civet</summary>

<details><summary>158 bytes (sample solution)</summary>

```Civet
// Printing
console.log 'Hello, World!'

// Looping
for i of [0..9]
    console.log i

// Accessing arguments
for arg of process.argv[2..]
    console.log arg
```
</details>

</details>

<details><summary>CJam</summary>

<details><summary>82 bytes (sample solution)</summary>

```CJam
e# Printing
"Hello, World!"

e# Looping
T{1_$+}9*]N*N

e# Accessing arguments
eaN*
```
</details>

</details>

<details><summary>Clojure</summary>

<details><summary>151 bytes (sample solution)</summary>

```Clojure
; Printing
(println "Hello, World!")

; Looping
(dotimes [i 10]
  (println i))

; Accessing arguments
(doseq [arg *command-line-args*]
  (println arg))
```
</details>

</details>

<details><summary>COBOL</summary>

<details><summary>386 bytes (sample solution)</summary>

```COBOL
program-id.example.

data division.
local-storage section.
1 n pic 99 value 0.
1 i pic 9999.
1 a pic X(99).
procedure division.

*> Printing
display "Hello, World!"

*> Looping
perform 10 times
display n(2- function log10(n):)
add 1 to n
end-perform.

*> Accessing arguments
accept i from argument-number
perform i times
accept a from argument-value
display a
end-perform.
end-program.

```
</details>

</details>

<details><summary>Coconut</summary>

<details><summary>158 bytes (sample solution)</summary>

```Coconut
import sys

# Printing
'Hello, World!' |> print

# Looping
for i in range(10):
    i |> print

# Accessing arguments
for arg in sys.argv[1:]:
    arg |> print
```
</details>

</details>

<details><summary>CoffeeScript</summary>

<details><summary>155 bytes (sample solution)</summary>

```CoffeeScript
# Printing
console.log 'Hello, World!'

# Looping
for i in [0..9]
    console.log i

# Accessing arguments
for arg in process.argv[2..]
    console.log arg
```
</details>

</details>

<details><summary>Common Lisp</summary>

<details><summary>176 bytes (sample solution)</summary>

```Common Lisp
; Printing
(write-line "Hello, World!")

; Looping
(loop for i from 0 to 9
    do (format t "~d~%" i)
)

; Accessing arguments
(loop for arg in *args*
    do (write-line arg)
)
```
</details>

</details>

<details><summary>Crystal</summary>

<details><summary>135 bytes (sample solution)</summary>

```Crystal
# Printing
puts "Hello, World!"

# Looping
(0..9).each do |i|
    puts i
end

# Accessing arguments
ARGV.each do |arg|
    puts arg
end
```
</details>

</details>

<details><summary>D</summary>

<details><summary>252 bytes (sample solution)</summary>

```D
import std.stdio;

void main(string[] argv) {
    // Printing
    writeln("Hello, World!");

    // Looping
    foreach (i; 0 .. 10) {
        writeln(i);
    }

    // Accessing arguments
    foreach (arg; argv[1 .. $]) {
        writeln(arg);
    }
}
```
</details>

</details>

<details><summary>Dart</summary>

<details><summary>211 bytes (sample solution)</summary>

```Dart
void main(List<String> argv) {
  // Printing
  print("Hello, World!");

  // Looping
  for (var i = 0; i < 10; i++) {
    print(i);
  }

  // Accessing arguments
  for (final arg in argv) {
    print(arg);
  }
}
```
</details>

</details>

<details><summary>Egel</summary>

<details><summary>242 bytes (sample solution)</summary>

```Egel
import "prelude.eg"

using System, List

def main =
    # Printing
    print "Hello, World!\n";

    # Looping
    map [ I -> print I "\n" ] (from_to 0 9);

    # Accessing arguments
    map [ ARG -> print ARG "\n" ] (drop 2 args);

    print
```
</details>

</details>

<details><summary>Elixir</summary>

<details><summary>137 bytes (sample solution)</summary>

```Elixir
# Printing
IO.puts "Hello, World!"

# Looping
for i <- 0..9, do: IO.puts i

# Accessing arguments
for arg <- System.argv, do: IO.puts arg
```
</details>

</details>

<details><summary>Erlang</summary>

<details><summary>234 bytes (sample solution)</summary>

```Erlang
main(Args) ->
  % Printing
  io:format("Hello, World!~n"),

  % Looping
  lists:foreach(fun(N) -> io:format("~p~n", [N]) end, lists:seq(0, 9)),

  % Accessing arguments
  lists:foreach(fun(Arg) -> io:format("~ts~n", [Arg]) end, Args).
```
</details>

</details>

<details><summary>F#</summary>

<details><summary>217 bytes (sample solution)</summary>

```F#
[<EntryPoint>]
let main args =
    // Printing
    printfn "Hello, World!"

    // Looping
    for i in 0..9 do
        printfn "%d" i

    // Accessing arguments
    for arg in args do
        printfn "%s" arg

    0
```
</details>

</details>

<details><summary>Factor</summary>

<details><summary>124 bytes (sample solution)</summary>

```Factor
! Printing
"Hello, World!" print

! Looping
0 ..= 9 [ . ] each

! Accessing arguments
command-line get-global [ print ] each
```
</details>

</details>

<details><summary>Fennel</summary>

<details><summary>135 bytes (sample solution)</summary>

```Fennel
;; Printing
(print "Hello, World!")

;; Looping
(for [i 0 9]
  (print i))

;; Accessing arguments
(each [i a (ipairs arg)]
  (print a))
```
</details>

</details>

<details><summary>Forth</summary>

<details><summary>217 bytes (sample solution)</summary>

```Forth
\ Printing
.( Hello, World!) CR

\ Looping
: looping
    10 0 do i 0 .r cr loop ;
looping

\ Accessing arguments
: accessing-arguments
    begin next-arg 2dup d0<> while type CR repeat 2drop ;
accessing-arguments

bye
```
</details>

</details>

<details><summary>Fortran</summary>

<details><summary>277 bytes (sample solution)</summary>

```Fortran
character(len=32) :: s
integer :: i

! Printing
print "(a)", "Hello, World!"

! Looping
do i = 0, 9
    print "(i0)", i
end do

! Accessing arguments
! (NOTE: getarg() and iargc() are GNU Fortran extensions)
do i = 1, iargc()
    call getarg(i,s)
    print "(a)", s
end do

end
```
</details>

</details>

<details><summary>Gleam</summary>

<details><summary>307 bytes (sample solution)</summary>

```Gleam
import argv
import gleam/int
import gleam/io
import gleam/list

pub fn main() {
  // Printing
  io.println("Hello, World!")

  // Looping
  list.range(0, 9)
  |> list.each(fn(i) { io.println(int.to_string(i)) })

  // Accessing arguments
  argv.load().arguments
  |> list.each(fn(arg) { io.println(arg) })
}
```
</details>

</details>

<details><summary>Go</summary>

<details><summary>275 bytes (sample solution)</summary>

```Go
package main

import (
    "fmt"
    "os"
)

func main() {
    // Printing
    fmt.Println("Hello, World!")

    // Looping
    for i := range 10 {
        fmt.Println(i)
    }

    // Accessing arguments
    for _, arg := range os.Args[1:] {
        fmt.Println(arg)
    }
}
```
</details>

</details>

<details><summary>GolfScript</summary>

<details><summary>121 bytes (sample solution)</summary>

```GolfScript
# Printing
"Hello, World!"puts

# Looping
10,{p}/

# The stack is initialized with one element, an array of arguments:
n*
```
</details>

</details>

<details><summary>Groovy</summary>

<details><summary>135 bytes (sample solution)</summary>

```Groovy
// Printing
println "Hello, World!"

// Looping
for (i in 0..9)
    println i

// Accessing arguments
for (arg in args)
    println arg
```
</details>

</details>

<details><summary>Harbour</summary>

<details><summary>164 bytes (sample solution)</summary>

```Harbour
LOCAL i

// Printing
?? "Hello, World!"

// Looping
FOR i := 0 TO 9
    ? hb_ntos( i )
NEXT

// Accessing arguments
FOR i := 1 TO PCount()
    ? hb_PValue( i )
NEXT
```
</details>

</details>

<details><summary>Hare</summary>

<details><summary>267 bytes (sample solution)</summary>

```Hare
use fmt;
use os;

export fn main() void = {
    // Printing
    fmt::println("Hello, World!")!;

    // Looping
    for (let i = 0; i < 10; i += 1)
        fmt::println(i)!;

    // Accessing arguments
    for (let arg .. os::args[1..])
        fmt::println(arg)!;
};
```
</details>

</details>

<details><summary>Haskell</summary>

<details><summary>187 bytes (sample solution)</summary>

```Haskell
import System.Environment

main = do
  -- Printing
  putStrLn "Hello, World!"

  -- Looping
  mapM print [0..9]

  -- Accessing arguments
  args <- drop 1 <$> getArgs
  mapM putStrLn args
```
</details>

</details>

<details><summary>Haxe</summary>

<details><summary>282 bytes (sample solution)</summary>

```Haxe
class Main {
    static public function main() {
        // Printing
        Sys.println("Hello, World!");

        // Looping
        for (i in 0...10)
            Sys.println(i);

        // Accessing arguments
        for (arg in Sys.args())
            Sys.println(arg);
    }
}
```
</details>

</details>

<details><summary>Hexagony</summary>

<details><summary>650 bytes (sample solution)</summary>

```Hexagony
          \ P r i n t i n g .
         \ H ; e ; l ; ; o ; \
        / o ; W ; 0 P ; 2 Q < .
       . > ; r ; l ; d ; P 1 ; \
      > * . . . . . . . . . . < .
     . . . . . . . . . . . . . . .
    . . L o o p i n g . . . . . . .
   \ 1 0 ; " $ / } ! ) " ; \ . . . .
  . . . . . . . > . - " = < . . . . .
 . / . . . . . < . . . . . . . . . . .
  . . . . . . . . . . . . . . . . . .
   . . . A c c e s s i n g . . . . .
    . . . A r g u m e n t s . . . .
     . . . . . . > \ . @ . . . . .
      . > $ > , < \ ) < . . . . .
       . . \ . ; / $ 0 / . . . .
        . A r g u m e n t s . .
         . a r e . N U L L . .
          t e r m i n a t e d
```
</details>

</details>

<details><summary>Hush</summary>

<details><summary>182 bytes (sample solution)</summary>

```Hush
# Printing
std.print("Hello, World!")

# Looping
for i in std.range(0, 10, 1) do
    std.print(i)
end

# Accessing arguments
for arg in std.iter(std.args()) do
    std.print(arg)
end
```
</details>

</details>

<details><summary>Hy</summary>

<details><summary>161 bytes (sample solution)</summary>

```Hy
; Printing
(print "Hello, World!")

; Looping
(for [i (range 10)]
    (print i))

; Accessing arguments
(for [arg (get sys.argv (slice 1 None))]
    (print arg))
```
</details>

</details>

<details><summary>iogii</summary>

<details><summary>98 bytes (sample solution)</summary>

```iogii
# Process input in raw mode
,

# Printing
"Hello, World!
"

# Looping
10T

# Accessing arguments
$
```
</details>

</details>

<details><summary>J</summary>

<details><summary>97 bytes (sample solution)</summary>

```J
NB.Printing
echo'Hello, World!'

NB.Looping
echo i.10 1

NB.Accessing arguments
echo each 2}.ARGV
```
</details>

</details>

<details><summary>Janet</summary>

<details><summary>146 bytes (sample solution)</summary>

```Janet
# Printing
(print "Hello, World!")

# Looping
(for i 0 10
  (print i))

# Accessing arguments
(each arg (tuple/slice (dyn :args) 1)
  (print arg))
```
</details>

</details>

<details><summary>Java</summary>

<details><summary>323 bytes (sample solution)</summary>

```Java
class Main {
    public static void main(String[] args) {
        // Printing
        System.out.println("Hello, World!");

        // Looping
        for (int i = 0; i < 10; i++)
            System.out.println(i);

        // Accessing arguments
        for (String arg : args)
            System.out.println(arg);
    }
}
```
</details>

</details>

<details><summary>JavaScript</summary>

<details><summary>157 bytes (sample solution)</summary>

```JavaScript
// Printing
print("Hello, World!");

// Looping
for (let i = 0; i < 10; i++)
    print(i);

// Accessing arguments
for (let arg of arguments)
    print(arg);
```
</details>

</details>

<details><summary>jq</summary>

<details><summary>91 bytes (sample solution)</summary>

```jq
# Printing
"Hello, World!",

# Looping
range(10),

# Accessing arguments
$ARGS.positional[]
```
</details>

</details>

<details><summary>Julia</summary>

<details><summary>135 bytes (sample solution)</summary>

```Julia
# Printing
println("Hello, World!")

# Looping
for i=0:9
    println(i)
end

# Accessing arguments
for arg in ARGS
    println(arg)
end
```
</details>

</details>

<details><summary>K</summary>

<details><summary>73 bytes (sample solution)</summary>

```K
/Printing
`0:"Hello, World!"

/Looping
`0:$!10

/Accessing arguments
`0:x
```
</details>

</details>

<details><summary>Kotlin</summary>

<details><summary>138 bytes (sample solution)</summary>

```Kotlin
// Printing
println("Hello, World!")

// Looping
for (i in 0..9)
    println(i)

// Accessing arguments
for (arg in args)
    println(arg)
```
</details>

</details>

<details><summary>Lua</summary>

<details><summary>144 bytes (sample solution)</summary>

```Lua
-- Printing
print("Hello, World!")

-- Looping
for i = 0, 9 do
    print(i)
end

-- Accessing arguments
for i = 1, #arg do
    print(arg[i])
end
```
</details>

</details>

<details><summary>Nim</summary>

<details><summary>149 bytes (sample solution)</summary>

```Nim
import os

# Printing
echo "Hello, World!"

# Looping
for i in 0 .. 9:
    echo i

# Accessing arguments
for arg in commandLineParams():
    echo arg
```
</details>

</details>

<details><summary>OCaml</summary>

<details><summary>207 bytes (sample solution)</summary>

```OCaml
(* Printing *)
print_endline "Hello, World!";

(* Looping *)
for i = 0 to 9 do
  Printf.printf "%d\n" i
done;

(* Accessing arguments *)
Sys.argv
  |> Array.to_list
  |> List.tl
  |> List.iter print_endline;
```
</details>

</details>

<details><summary>Odin</summary>

<details><summary>272 bytes (sample solution)</summary>

```Odin
package main

import "core:fmt"
import "core:os"

main :: proc() {
    // Printing
    fmt.println("Hello, World!")

    // Looping
    for i in 0..<10 {
        fmt.println(i)
    }

    // Accessing arguments
    for arg in os.args[1:] {
        fmt.println(arg)
    }
}
```
</details>

</details>

<details><summary>Pascal</summary>

<details><summary>222 bytes (sample solution)</summary>

```Pascal
var
    i: integer;
begin
    { Printing }
    writeLn('Hello, World!');

    { Looping }
    for i := 0 to 9 do
        writeLn(i);

    { Accessing arguments }
    for i := 1 to argc - 1 do
        writeLn(argv[i]);
end.
```
</details>

</details>

<details><summary>Perl</summary>

<details><summary>153 bytes (sample solution)</summary>

```Perl
# Printing
say 'Hello, World!';

# Looping
say for 0..9;

# Accessing arguments
say for @ARGV;

# Code is run under -E, all current features are enabled.
```
</details>

</details>

<details><summary>PHP</summary>

<details><summary>168 bytes (sample solution)</summary>

```PHP
# Printing
echo "Hello, World!\n";

# Looping
for ($i = 0; $i < 10; $i++)
    echo "$i\n";

# Accessing arguments
for ($i = 1; $i < $argc; $i++)
    echo "$argv[$i]\n";
```
</details>

</details>

<details><summary>Picat</summary>

<details><summary>329 bytes (sample solution)</summary>

```Picat
main =>
    % Printing
    println("Hello, World!"),

    % Looping
    foreach (I in 0..9)
        println(I)
    end.

main(Args) =>
    % Printing
    println("Hello, World!"),

    % Looping
    foreach (I in 0..9)
        println(I)
    end,

    % Accessing arguments
    foreach (Arg in Args)
        println(Arg)
    end.
```
</details>

</details>

<details><summary>PowerShell</summary>

<details><summary>162 bytes (sample solution)</summary>

```PowerShell
# Printing
Write-Host 'Hello, World!'

# Looping
ForEach ($i in 0..9) {
    Write-Host $i
}

# Accessing arguments
ForEach ($arg in $args) {
    Write-Host $arg
}
```
</details>

</details>

<details><summary>Prolog</summary>

<details><summary>179 bytes (sample solution)</summary>

```Prolog
% Printing
:- writeln("Hello, World!").

% Looping
:- numlist(0, 9, List),
   maplist(writeln, List).

% Accessing arguments
:- prolog_flag(argv, Args),
   maplist(writeln, Args).
```
</details>

</details>

<details><summary>Python</summary>

<details><summary>152 bytes (sample solution)</summary>

```Python
import sys

# Printing
print('Hello, World!')

# Looping
for i in range(10):
    print(i)

# Accessing arguments
for arg in sys.argv[1:]:
    print(arg)
```
</details>

</details>

<details><summary>Qore</summary>

<details><summary>171 bytes (sample solution)</summary>

```Qore
# Printing
print("Hello, World!\n");

# Looping
foreach int i in (0..9)
    printf("%d\n", i);

# Accessing arguments
foreach string arg in (ARGV)
    printf("%s\n", arg);
```
</details>

</details>

<details><summary>R</summary>

<details><summary>158 bytes (sample solution)</summary>

```R
# Printing
write("Hello, World!", 1)

# Looping
for (i in 0:9) {
    write(i, 1)
}

# Accessing arguments
for (arg in commandArgs(TRUE)) {
    write(arg, 1)
}
```
</details>

</details>

<details><summary>Racket</summary>

<details><summary>167 bytes (sample solution)</summary>

```Racket
; Printing
(displayln "Hello, World!")

; Looping
(for-each println (range 10))

; Accessing arguments
(for ([arg (current-command-line-arguments)])
  (displayln arg))
```
</details>

</details>

<details><summary>Raku</summary>

<details><summary>96 bytes (sample solution)</summary>

```Raku
# Printing
say 'Hello, World!';

# Looping
.say for ^10;

# Accessing arguments
.say for @*ARGS;
```
</details>

</details>

<details><summary>Rebol</summary>

<details><summary>144 bytes (sample solution)</summary>

```Rebol
; Printing
print "Hello, World!"

; Looping
for i 0 9 1 [
    print i
]

; Accessing arguments
foreach arg system/options/args [
    print arg
]
```
</details>

</details>

<details><summary>Rexx</summary>

<details><summary>132 bytes (sample solution)</summary>

```Rexx
-- Printing
say "Hello, World!"

-- Looping
do i = 0 to 9
    say i
end

-- Accessing arguments
do i = 1 to arg()
    say arg(i)
end
```
</details>

</details>

<details><summary>Rockstar</summary>

<details><summary>129 bytes (sample solution)</summary>

```Rockstar
(Printing)
print "Hello, World!"

(Looping)
for x in 10
  print x
end

(Accessing arguments)
for arg in arguments
  print arg
end
```
</details>

</details>

<details><summary>Ruby</summary>

<details><summary>135 bytes (sample solution)</summary>

```Ruby
# Printing
puts 'Hello, World!'

# Looping
(0..9).each do |i|
    puts i
end

# Accessing arguments
ARGV.each do |arg|
    puts arg
end
```
</details>

</details>

<details><summary>Rust</summary>

<details><summary>231 bytes (sample solution)</summary>

```Rust
fn main() {
    // Printing
    println!("Hello, World!");

    // Looping
    for i in 0..10 {
        println!("{i}");
    }

    // Accessing arguments
    for arg in std::env::args().skip(1) {
        println!("{arg}");
    }
}
```
</details>

</details>

<details><summary>Scala</summary>

<details><summary>127 bytes (sample solution)</summary>

```Scala
// Printing
println("Hello, World!")

// Looping
for (i <- 0 to 9)
    println(i)

// Accessing arguments
args.foreach(println)
```
</details>

</details>

<details><summary>Scheme</summary>

<details><summary>207 bytes (sample solution)</summary>

```Scheme
; Printing
(printf "~a~n" "Hello, World!")

; Looping
(for-each (lambda (i) (display i) (newline)) (iota 10))

; Accessing arguments
(for-each (lambda (arg) (display arg) (newline)) (command-line-arguments))
```
</details>

</details>

<details><summary>sed</summary>

<details><summary>330 bytes (sample solution)</summary>

```sed
# Printing
1i Hello, World!

# Looping
2,$ b

h
s/.*/0/
:loop
p
y/012345678/123456789/
/9/ !b loop
G

# Accessing arguments
# (... automatic, one per line ...)

# Arguments are available via STDIN,
# each argument is separated with a null byte.
# The code is run with -E and -z options.
# Output replaces null bytes with newlines.
```
</details>

</details>

<details><summary>SQL</summary>

<details><summary>329 bytes (sample solution)</summary>

```SQL
-- Printing
SELECT 'Hello, World!';

-- Looping
WITH loop(i) AS (
    SELECT 0
    UNION ALL
    SELECT i + 1 FROM loop
    WHERE i < 9
)
SELECT i FROM loop;

-- Accessing arguments
SELECT arg FROM argv;

-- Only the first column of the first result set will be printed,
-- NULL values will be skipped, and the dialect is SQLite.
```
</details>

</details>

<details><summary>Squirrel</summary>

<details><summary>173 bytes (sample solution)</summary>

```Squirrel
// Printing
print("Hello, World!\n");

// Looping
for (local i = 0; i < 10; i++)
    printf("%d\n", i);

// Accessing arguments
foreach (arg in vargv)
    print(arg + "\n");
```
</details>

</details>

<details><summary>Stax</summary>

<details><summary>76 bytes (sample solution)</summary>

```Stax
`Printing`d
"Hello, World!"P

`Looping`d
0P9R{P}F

`Accessing arguments`d
Lm
```
</details>

</details>

<details><summary>Swift</summary>

<details><summary>160 bytes (sample solution)</summary>

```Swift
// Printing
print("Hello, World!")

// Looping
for i in 0...9 {
    print(i)
}

// Accessing arguments
for arg in CommandLine.arguments[1...] {
    print(arg)
}
```
</details>

</details>

<details><summary>Tcl</summary>

<details><summary>150 bytes (sample solution)</summary>

```Tcl
# Printing
puts "Hello, World!"

# Looping
for {set x 0} {$x < 10} {incr x} {
    puts $x
}

# Accessing arguments
foreach arg $argv {
    puts $arg
}
```
</details>

</details>

<details><summary>TeX</summary>

<details><summary>218 bytes (sample solution)</summary>

```TeX
% Printing
Hello, World!

% Looping
\newcount\i
\loop\ifnum\i<10
    \the\i\endgraf
    \advance\i by1
\repeat

% Accessing arguments
\newcount\j
\loop\ifnum\j<\argc\relax
    \argv\j\endgraf
    \advance\j by1
\repeat
```
</details>

</details>

<details><summary>Uiua</summary>

<details><summary>88 bytes (sample solution)</summary>

```Uiua
# Printing
&p"Hello, World!"

# Looping
∵&p⇡10

# Accessing arguments
∵&p↘1&args
```
</details>

</details>

<details><summary>V</summary>

<details><summary>162 bytes (sample solution)</summary>

```V
import os

// Printing
println('Hello, World!')

// Looping
for i in 0..10 {
    println(i)
}

// Accessing arguments
for arg in os.args[1..] {
    println(arg)
}
```
</details>

</details>

<details><summary>VimL</summary>

<details><summary>175 bytes (sample solution)</summary>

```VimL
" Printing
i
Hello, World!
.

" Looping
for i in range(10)
    pu=i
endfo

" Accessing arguments
for a in args
    pu=a
endfo

" Make sure to save the file when you're done!
w
```
</details>

</details>

<details><summary>Vyxal</summary>

<details><summary>80 bytes (sample solution)</summary>

```Vyxal
## Printing
"Hello, World!",

## Looping
9ʁ (n,}

## Accessing arguments
#? (,}
```
</details>

</details>

<details><summary>Wren</summary>

<details><summary>179 bytes (sample solution)</summary>

```Wren
import "os" for Process

// Printing
System.print("Hello, World!")

// Looping
for (i in 0..9) System.print(i)

// Accessing arguments
for (a in Process.arguments) System.print(a)
```
</details>

</details>

<details><summary>Zig</summary>

<details><summary>343 bytes (sample solution)</summary>

```Zig
const std = @import("std");

pub fn main() !void {
    const stdout = std.io.getStdOut().writer();

    // Printing
    try stdout.print("Hello, World!\n", .{});

    // Looping
    for (0..10) |i|
        try stdout.print("{}\n", .{i});

    // Accessing arguments
    for (std.os.argv[1..]) |arg|
        try stdout.print("{s}\n", .{arg});
}
```
</details>

</details>

