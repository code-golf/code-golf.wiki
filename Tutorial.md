It's preferred that golfers don't publicly post full solutions to most holes on this site, but the [Tutorial](https://code.golf/tutorial) hole is an exception. This page aims to share golf knowledge by hosting concise or interesting Tutorial solutions, with explanations where they would be helpful.

Languages where the current best-known solution is visible on the wiki are marked with 🥇.

<details><summary>🥇 ><></summary>

Bytes/Chars 🥇: _42b/42c_

```><>
/:?!aoi!
/aoln0la=?
/ol?!
/"!dlroW ,olleH"
```

Sample code: _286b/286c_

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

<details><summary>🥇 05AB1E</summary>

Bytes 🥇: _23b/21c_

```05AB1E
"Hello, World!"9Ý`|`»
```

Chars 🥇: _28b/14c_

```05AB1E
9Ý|«”Ÿ™,‚ï!”š»
```

Sample code: _77b/65c_

```05AB1E
"Printing"
”Ÿ™,‚ï!”,

"Looping"
9ƒN,}

"Accessing arguments"
|»,}
```

</details>

<details><summary>🥇 ALGOL 68</summary>

Bytes/Chars 🥇: _76b/76c_

```ALGOL 68
FORiTO 99DOprint((11<i|argv(i-7)|:i=1|"Hello, World!"|REPR(i+46))+REPR 10)OD
```
---

Alternate:

```ALGOL 68
FORiTO 99DOprint((i<2|"Hello, World!"|:i<12|REPR(i+46)|argv(i-7))+REPR 10)OD
```

```ALGOL 68
FORiTO 99DOprint(((i+18)%10|"Hello, World!",REPR(i+46)|argv(i-7))+REPR 10)OD
```

Sample code: _193b/193c_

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

<details><summary>🥇 APL</summary>

Bytes/Chars 🥇: _59b/42c_

```APL
2401⌶1
⎕←¨'Hello, World!'0,(⍳9),1↓⍎8⊃⎕NL-3
```

Sample code: _141b/109c_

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

<details><summary>🥇 ArkScript</summary>

Bytes/Chars 🥇: _72b/72c_

```ArkScript
(puts(format"Hello, World!
0
1
2
3
4
5
6
7
8
9
{:nl}"builtin__sys:args))
```

Sample code: _204b/204c_

```ArkScript
(import std.List)
(import std.Sys)

# Printing
(print "Hello, World!")

# Looping
(list:forEach (list:iota 0 10) (fun (i) (print i)))

# Accessing arguments
(list:forEach sys:args (fun (arg) (print arg)))
```

</details>

<details><summary>🥇 Arturo</summary>

Bytes/chars 🥇: _40b/40c_

```Arturo
loop++["Hello, World!"]++@0..9arg=>print
```

Sample code: _123b/123c_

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

<details><summary>🥈 Assembly</summary>

Bytes 🥈: _55b_

```Assembly
.intel_syntax

; The message is stored in .text (at 0x400000) so we can initialize using "bts esi, 22", saving a byte over "push 0x401000" or similar
section .text
msg: db "Hello, World!\n0"

section main, "wax"
global _start
_start:
    pop rdi
    pop rdi ; Set 'rsp' to point to 'argv[1]'
    bts esi, 22
loop:
    cmp byte [rsi], dl ; 'dl' <= 0x01, so if null-byte, replace it with newline
    jge skip
    mov byte [rsi], '\n'
skip:
    mov al, 1 ; 'rax' is always empty aside from its lowest byte, so we can save bytes here
    mov edi, eax
    mov dl, 1
    syscall
    lodsb ; Used as one-byte "inc rsi", we disregard resulting contents of 'al'
    jge loop ; Flags are preserved from previous 'cmp', so jump to loop if not null
    std
    lodsb
    mov byte [rsi], bl ; Setting/clearing direction flag and decrementing 'rsi' using 'lodsb' takes four bytes
                       ; (same as "sub rsi, 2"), but we save an offset byte here
    lodsb
    cld
    cmp byte [rsi], '9' ; If we've just printed a number (e.g. "0\n"), increment it and print again
    inc byte [rsi]
    jb loop
    pop rsi
    jmp loop
```

This solution utilizes a few main optimizations described below, as well as micro-optimizations described in comments, and in great detail [here](https://code.golf/wiki/langs/assembly).

As mentioned on the wiki, exiting via segfault directly saves at least six bytes compared to calling exit(), and saves even more as we can disregard 'argc' and loop unconditionally.

Printing character-by-character directly saves about six bytes compared to calculating string length, and allows for more simple looping logic.

Storing a single '0' in 'msg' rather than all the digits saves eighteen bytes, and the additional incrementing logic costs thirteen.

To-fixed code: _51b_
```Assembly
.intel_syntax noprefix
pop rbx
push rbx
push rsi
pop rbp
leave
cdq
and bh,bl
nop
add al,0x2a
push rax
pop rdi
sub al,0x11
push rax
pop rbp
push 0x2f
a:
jne a
pop rax
add al,1
push rax
cmp al,0x3a
push rsp
pop rdi
b:
jb b
pop rax
pop rdi
push rax
push rbp
push rbx
ret
nop
db "Hello, World!"
```
This code is extracted from zzh1996's 59 bytes C solution, but this is segfaulting
exactly in the leave (6th) line. Feel free to edit if you fixed the segfault.

Sample code: _123b_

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

<details><summary>🥇 AWK</summary>

Bytes/chars 🥇: _43b/43c_

```AWK
{for(;i<11;)print i++?i-2:"Hello, World!"}1
```

Sample code: _439b/439c_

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

<details><summary>🥇 Bash</summary>

Bytes/chars 🥇: _35b/35c_

```Bash
history -p Hello,\ World! {0..9} $@
```

Sample code: _133b/133c_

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

<details><summary>BASIC</summary>

Placeholder: _71b/71c_ (Feel free to replace)

```BASIC
?"Hello, World!
var i=0u
for i=0to 99
?iif(i<10,""&i,command(i-9))
next
```

Sample code: _176b/176c_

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

<details><summary>Befunge</summary>

Bytes/chars 🥈: _40/40c_

```Befunge
a_v,kd"Hello, World!"
kv>.a,1+::9`
>#@~,
```

Sample code: _178b/178c_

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

<details><summary>🥇 Berry</summary>

Bytes/chars 🥇: _56b/56c_

```Lua
for n:~0..;print(~n?n>9?_argv[n-9]:n:'Hello, World!')end
```

Sample code: _135b/135c_

```Lua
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

<details><summary>🥇 BQN</summary>


Bytes 🥇: _52b/40c_

```BQN
•Out"Hello, World!"
•Show¨↕10
•Out¨•args
```

Chars 🥇: _55b/38c_

```BQN
•Out¨"Hello, World!"<⊸∾•args∾˜•Fmt¨↕10
```

Sample code: _100b/88c_

```BQN
# Printing
•Out "Hello, World!"

# Looping
•Show ¨↕10

# Accessing arguments
•Out ¨•args
```

</details>

<details><summary>🥇 brainfuck</summary>

Bytes/chars 🥇: _115b/115c_

```brainfuck
+[-->-[>>+>-----<<]<--<---]>-.>>>+.>>..+++[.+>]-<[-]-<<<-.+++.------.<<-.>>>++>.[--->+>+<<]>[>.<-<<+.>>],[>.<[.,],]
```

The bulk of this code is for printing "Hello, World!" with convenient leftovers on the tape, making use of (a variation on) [this optimal snippet](https://codegolf.stackexchange.com/questions/55422/hello-world/163590#163590).

Sample code: _431b/431c_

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

<details><summary> C</summary>

Bytes/Chars : _59b/56c_

```C
main="[SV]ə ߐ&#4;*P_,&#17;P]j/u&#13;X&#4;&#1;P<:T_r&#3;X_PUSÐHello, World!";
```
(Note: Whoever pasted this didn't transfer over some hidden characters, so it doesn't work)

```C
main="[SV]ə ߐ*P_,P]j/u?XP<:T_rX_PUSÐHello, World!";
```
Replace the question mark by a CR (hold alt down and type "D").

Bytes/Chars: _68b/68c_

```C
main(i,s)int**s;{main(puts(++*"."/58?*++s:"Hello, World!"-!i*2),s);}
```

Bytes/Chars: _70b/70c_

```C
c=47;main(n,v)int**v;{main(puts(n?"Hello, World!":++c<58?&c:*++v),v);}
```


Alternate: _71b/71c_

```C
main(n,x)char**x;{for(++**x;x+=++**x>57;)n=puts(n?"Hello, World!":*x);}
```

This solution utilizes two facts; None of the provided arguments start with a character that would have a small ascii value under 58. Secondly, the first C argument in every hole is set as string `"-"` consisting of just a minus sign (ascii 45). It works, as this solution manages to increment the first character three times before printing.


Alternate: _72b/72c_

```C
i=47;main(c,v)long*v;{for(puts("Hello, World!");;)puts(i++>56?*++v:&i);}
```

Sample code: _276b/276c_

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

<details><summary>🥇 C#</summary>

Bytes/chars 🥇: _73b/73c_

```C#
for(int i=-2;;)Console.WriteLine(++i<0?"Hello, World!":i>9?args[i-10]:i);
```

Sample code: _372b/372c_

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

<details><summary>C++</summary>

Placeholder: _96b/96c_ (Feel free to replace)

```C++
#import<ios>
int main(int c,char**v){for(*(*v+=3)=46;v+=++**v>57;)c=puts(c?"Hello, World!":*v);}
```

Sample code: _410b/410c_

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

<details><summary>🥇 Civet</summary>

Bytes 🥇: _63b_
```
(["Hello, World!"]++[0..9]++process.argv[>1]).map console.log .
```

Chars 🥇: _59c_
```
["Hello, World!"]⧺[0‥9]⧺process.argv[>1]▷.map console.log .
```

Sample code: _158b/158c_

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

<details><summary>🥇 CJam</summary>

Bytes/chars 🥇: _23b/23c_

```CJam
"Hello, World!
"A,ea+N*
```

Sample code: _82b/82c_

```CJam
e# Printing
"Hello, World!"

e# Looping
T{1_$+}9*]N*N

e# Accessing arguments
eaN*
```

</details>

<details><summary>🥇 Clojure</summary>

Bytes/chars 🥇: _65b/65c_

```Clojure
(mapv println`("Hello, World!"~@(range 10)~@*command-line-args*))
```

Sample code: _151b/151c_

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

<details><summary>COBOL</summary>

Bytes/chars: _186b/186c_

This program loops infinitely until it encounters an empty argument. Notice that we have to manually clear `a` on each loop iteration, since `accept a from argument-value` will simply leave `a` unmodified once it reaches the end of the argument list.

```COBOL
program-id.x.data division.local-storage section.
1 a pic X(99) value"Hello,, World!
0
1
2
3
4
5
6
7
8
9"procedure division.b.display a
set a to""accept a from argument-value
if a>""go b
```

Sample code: _386b/386c_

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

<details><summary>🥇 Coconut</summary>

Bytes/chars 🥇: _53b/53c_

```Coconut
*print`map`['Hello, World!';range 10]+os.sys.argv[1:]
```

Sample code: _158b/158c_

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

<details><summary>🥇 CoffeeScript</summary>

Bytes/chars 🥇: _69b/69c_

```CoffeeScript
console.log ["Hello, World!",...[0..9],...process.argv[2..]].join"\n"
```

Sample code: _155b/155c_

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

<details><summary>🥇 Common Lisp</summary>

Bytes/chars 🥇: _58b/58c_

```Common Lisp
(format t"Hello, World!
0
1
2
3
4
5
6
7
8
9~{
~a~}"*args*)
```

Sample code: _176b/176c_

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

<details><summary>🥇 Crystal</summary>

Bytes/chars 🥇: 43b/43c

Although Crystal is similar to Ruby in many ways, one significant difference is the behavior of `puts`, which unlike in Ruby, does not automatically flatten its arguments and separate them by newlines.

```Crystal
puts ["Hello, World!",*0..9,*ARGV].join "
"
```

Sample code: _135b/135c_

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

<details><summary>🥇 D</summary>

Bytes/chars 🥇: _86b/86c_

```D
import std;@0main(string[]a){a[0]="Hello, World!
0
1
2
3
4
5
6
7
8
9";a.each!writeln;}
```

Sample code: _252b/252c_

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

<details><summary>🥇 Dart</summary>

Bytes/chars 🥇: _65b/65c_

```Dart
main(a,b){for(b=-2;;)print(++b<0?"Hello, World!":9<b?a[b-10]:b);}
```

Sample code: _211b/211c_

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

<details><summary>Egel</summary>

Bytes/chars 🥈: _115b/115c_ (Feel free to replace)

```Egel
import"prelude.eg"using System,List
def main=map[X->print X"\n"](cons"Hello, World!"(from_to 0 9++drop 2args));none
```

Sample code: _242b/242c_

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

<details><summary>Elixir</summary>

Placeholder: _69b/69c_ (Feel free to replace)

```Elixir
Enum.map ["Hello, World!",0,1,2,3,4,5,6,7,8,9|System.argv],&IO.puts&1
```

Sample code: _137b/137c_

```Elixir
# Printing
IO.puts "Hello, World!"

# Looping
for i <- 0..9, do: IO.puts i

# Accessing arguments
for arg <- System.argv, do: IO.puts arg
```

</details>

<details><summary>🥇 Erlang</summary>

Bytes/chars 🥇: _64b/64c_

```Erlang
main(A)->io:read("Hello, World!"++[[$
,X]||X<-"0123456789"++A]).
```

Sample code: _234b/234c_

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

<details><summary>🥇 F#</summary>

🥇 _81b/81c_ (Found by AI)

```F#
let(%)a=Seq.iter(printfn"%O")
let[<EntryPoint>]m a=0%["Hello, World!"]%[0..9]%a;0
```

Sample code: _217b/217c_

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

<details><summary>Factor</summary>

Bytes/chars 🥈: _66b/66c_ (Feel free to replace)

```Factor
[I Hello, World!
I] 0 ..= 9 stack. command-line get [ print ] each
```

Sample code: _124b/124c_

```Factor
! Printing
"Hello, World!" print

! Looping
0 ..= 9 [ . ] each

! Accessing arguments
command-line get-global [ print ] each
```

</details>

<details><summary>Fennel</summary>

Bytes/chars 🥈: _68b/68c_ (Feel free to replace)

```fennel
(io.write"Hello, World!
0
1
2
3
4
5
6
7
8
9
" (table.concat arg"
"))
```

Sample code: _135b/135c_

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

<details><summary>🥇 Forth</summary>

Bytes/chars 🥇: _70b/70c_

```Forth
: x ." Hello, World!"10. do cr i . loop 'e 1 do cr i arg type loop ; x
```

Sample code: _217b/217c_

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

<details><summary>Fortran</summary>

🥉: _102b/102c_ (Feel free to replace)

```Fortran
character*32s
print'("Hello, World!"10(/i0))',(i,i=0,9)
do1 i=1,99
call getarg(i,s)
1 print'(a)',s
end
```

Sample code: _285b/285c_

```Fortran
integer :: i
character(len=256) :: arg

! Printing
print "(a)", "Hello, World!"

! Looping
do i = 0, 9
    print "(i0)", i
end do

! Accessing arguments
! (NOTE: getarg() and iargc() are GNU Fortran extensions)
do i = 1, iargc()
    call getarg(i, arg)
    print "(a)", arg
end do

end
```

</details>

<details><summary>Gleam</summary>

Bytes/chars: _142b/142c_ (Feel free to replace)

```Gleam
import gleam/io
import gleam/list
pub fn main(){list.map(["Hello, World!
0
1
2
3
4
5
6
7
8
9",..argv.load().arguments],io.println)}import argv
```

Sample code: _307b/307c_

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

<details><summary>Go</summary>

Placeholder: _122b/122c_ (Feel free to replace)

```Go
package main
import(.`fmt`
.`os`)
func main(){Args[0]=`Hello, World!
0
1
2
3
4
5
6
7
8
9`
for _,a:=range Args{Println(a)}}
```

Sample code: _275b/275c_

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

<details><summary>🥇 GolfScript</summary>

Bytes/chars 🥇: _23b/23c_

```
"Hello, World!
"10,@+n*
```

Sample code: _121b/121c_

```GolfScript
# Printing
"Hello, World!"puts

# Looping
10,{p}/

# The stack is initialized with one element, an array of arguments:
n*
```

</details>

<details><summary>🥇 Groovy</summary>

Bytes/chars 🥇: _44b/44c_

```Groovy
['Hello, World!',*0..9,*args].any 0.&println
```

Sample code: _135b/135c_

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

<details><summary>Harbour</summary>

Bytes/chars 🥈: _94b/94c_ (Feel free to replace)

```Harbour
LOCAL i
??"Hello, World!"
FOR i:=0TO 9
?hb_ntos(i)
NEXT
FOR i:=1TO PCount()
?hb_PValue(i)
NEXT
```

Sample code: _164b/164c_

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

<details><summary>Hare</summary>

Bytes/chars 🥈: _124b/124c_ (Feel free to replace)

```Hare
use fmt;use os;export fn main()void={os::args[0]="Hello, World!
0
1
2
3
4
5
6
7
8
9";for(let a..os::args)fmt::println(a)!;};
```

Sample code: _267b/267c_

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

<details><summary>🥇 Haskell</summary>

Bytes/chars 🥇: _94b/94c_

```Haskell
import System.Environment
main=do _:a<-getArgs;mapM putStrLn$"Hello, World!":map show[0..9]++a
```

Sample code: _187b/187c_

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

<details><summary>🥇 Haxe</summary>

Bytes/chars 🥇: _82b/82c_

```Haxe
var main=()->Sys.print("Hello, World!
0
1
2
3
4
5
6
7
8
9
"+Sys.args().join("
"));
```

Uses [module-level fields](https://github.com/HaxeFoundation/haxe-evolution/blob/master/proposals/0007-module-level-funcs.md), which are undocumented.

Sample code: _282b/282c_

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

<details><summary>🥇 Hexagony</summary>

Bytes/chars 🥇: _63b/63c_

(Explanation to be written at some point)

```
1*H;1Po;o..Q2&(}:</,"'x&)'/>=_;{!)'-<.'>e;dl;l;=.\0;WP0$;|_\r=;
```

Sample code: _650b/650c_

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

<details><summary>🥇 Hush</summary>

Bytes/chars 🥇: _93b/93c_

```Hush
std.print("Hello, World!
0
1
2
3
4
5
6
7
8
9")for a in std.iter(std.args())do
std.print(a)end
```

Sample code: _182b/182c_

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

<details><summary>🥇 Hy</summary>

Bytes/chars 🥇: _61b/61c_

```Hy
(py "*map(print,['Hello, World!',*range(10)]+sys.argv[1:]),")
```
Simply the Python 🥇 executed from a string. This pattern is very often optimal in Hy, so perhaps it ought to be removed to keep the language interesting...

Sample code: _161b/161c_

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

<details><summary>🥇 iogii</summary>

Bytes/chars 🥇: _20b/20c_ (Feel free to replace)

```iogii
"Hello, World!
"10T$
```

Alternate:
```iogii
A10T"Hello, World!"C
```

Sample code: _68b/68c_

```iogii
# Printing
"Hello, World!\n"

# Looping
10T

# Accessing arguments
$
```

</details>

<details><summary>J</summary>

Bytes/chars 🥈: _37b/37c_

```J
echo&>0 1}&ARGV'Hello, World!';i.10 1
```

Sample code: _97b/97c_

```J
NB.Printing
echo'Hello, World!'

NB.Looping
echo i.10 1

NB.Accessing arguments
echo each 2}.ARGV
```

</details>

<details><summary>🥇 Janet</summary>

Bytes/chars 🥇: _58b/58c_

Compare to the more straightforward 59b/59c solution below. Instead of dropping the first argument, we can replace it with 9. That allows us to use `(range 9)` instead of `(range 10)`, saving one byte.

```Janet
(map print["Hello, World!";(range 9);(put(dyn :args)0 9)])
```

Bytes/chars 🥈: _59b/59c_

```Janet
(map print["Hello, World!";(range 10);(drop 1(dyn :args))])
```

Alternate 59b/59c which skips the first argument in a cleverer way, but ends up being the same length:

```Janet
(|(map print["Hello, World!";(range 10)$1;$&]);(dyn :args))
```

Sample code: _146b/146c_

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

<details><summary>🥇 Java</summary>

Bytes/chars 🥇: _113b/113c_ (Feel free to replace)

```Java
interface ${static void main(String[]a){for(int i=-2;;)System.out.println(++i<0?"Hello, World!":i>9?a[i-10]:i);}}
```

Sample code: _323b/323c_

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

<details><summary>🥇 JavaScript</summary>


Bytes/chars 🥇: _61b/61c_

There are (at least) three 61b solutions by hardcoding the numbers 0-9.

```JavaScript
print(`Hello, World!
0
1
2
3
4
5
6
7
8
9
`+arguments.join`
`)
```

Alternatively, the spread syntax can be used to create the digits 0-9:
```JavaScript
print(["Hello, World!",..."0123456789",...arguments].join`
`)
```

This variation abuses the mechanics of tagged templates:
```Javascript
print`Hello${[,..."0123456789",...arguments].join`
`} World!`
```

Without hardcoding: _64b/64c_

```Javascript
for(i=~(p=print)`Hello, World!`;i++<9;)p(i);p(arguments.join`
`)
```
There are two tricks worth noting: First, this solution assigns the `print` function to a variable, which saves bytes when there are more than 2 `print`s. Second, it uses the return value of `print` to initialize the loop counter, saving a byte.

Without hardcoding, single expression: _65b/65c_

```Javascript
print(["Hello, World!",...Array(10).keys(),...arguments].join`
`)
```
Sample code: _157b/157c_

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

<details><summary>🥇 jq</summary>

Bytes/chars 🥇: _35b/35c_

```jq
"Hello, World!",range(10),$ARGS[][]
```

Sample code: _91b/91c_

```jq
# Printing
"Hello, World!",

# Looping
range(10),

# Accessing arguments
$ARGS.positional[]
```

</details>

<details><summary>🥇 Julia</summary>

Bytes/chars 🥇 _36b/36c_

```Julia
println.(["Hello, World!";0:9;ARGS])
```

Sample code: _135b/135c_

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

<details><summary>🥇 K</summary>

Bytes/chars 🥇: _28b/28c_ (Feel free to replace)

```K
`0:($`"Hello, World!",!10),x
```

Sample code: _73b/73c_

```K
/Printing
`0:"Hello, World!"

/Looping
`0:$!10

/Accessing arguments
`0:x
```

</details>

<details><summary>🥇 Knight</summary>

Bytes/chars 🥇: _31b/31c_

```Knight
O++,"Hello, World!
0"123456789_
```

Sample code: _192b/192c_

```Knight
# Printing
; OUTPUT "Hello, World!"

# Looping
; = i 0
; WHILE > 10 i
    ; OUTPUT i
    : = i + i 1

# Accessing arguments
; = i 0
: WHILE > LENGTH _ i
    ; OUTPUT [GET _ i 1
    : = i + i 1
```

</details>

<details><summary>🥇 Kotlin</summary>

Bytes/chars 🥇: _50b/50c_

```Kotlin
((0..9)+args).fold("Hello, World!"){s,x->s+"\n$x"}
```

Sample code: _71b/71c_

```Kotlin
print("""Hello, World!
0
1
2
3
4
5
6
7
8
9
"""+args.joinToString("\n"))
```

Sample code: _138b/138c_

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

<details><summary>🥇 Lean</summary>

Bytes/Chars 🥇: _68b/68c_

```Lean
def main a:=("Hello, World!
0
1
2
3
4
5
6
7
8
9"::a).forM IO.println
```

Sample code: _206b/206c_

```Lean
def main (args : List String) : IO Unit := do
  -- Printing
  IO.println "Hello, World!"

  -- Looping
  for i in 0...10 do
    IO.println i

  -- Accessing arguments
  for arg in args do
    IO.println arg
```

</details>

<details><summary>🥇 Lua</summary>

Bytes/Chars 🥇: _67b/67c_

```Lua
print'Hello, World!'for i=-9,#arg do
print(i>0 and arg[i]or 9+i)end
```

Bytes/Chars 🥇: _67b/67c_

```Lua
print(table.concat({"Hello, World!",0,1,2,3,4,5,6,7,8,9,...},"\n"))
```

Sample code: _144b/144c_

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

<details><summary>🥇 Luau</summary>

Bytes/Chars 🥇: _65b/65c_

```Lua
for x,y in{"Hello, World!",0,1,2,3,4,5,6,7,8,9,...}do
print(y)end
```

Sample code: _145b/145c_

```Lua
-- Printing
print("Hello, World!")

-- Looping
for i = 0, 9 do
    print(i)
end

-- Accessing arguments
for _, arg in {...} do
    print(arg)
end
```

</details>

<details><summary>🥇 Nim</summary>

Bytes/Chars 🥇: _76b/76c_

```Nim
import os
echo"Hello, World!"
for i in..99:echo if i>9:paramstr i-9 else: $i
```

Note: This has a chance to fail; the `99` has to be replaced with `109` for it to work 100% of the time, at the cost of 1 byte.

Sample code: _149b/149c_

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

<details><summary>🥇 OCaml</summary>

Bytes/chars 🥇: _72b/72c_

```OCaml
let p=print_endline;;p"Hello, World!
0
1
2
3
4
5
6
7
8
9";Arg.parse[]p""
```

Sample code: _207b/207c_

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

<details><summary>Odin</summary>

Placeholder: _145b/145c_ (Feel free to replace)

```Odin
package main
import"core:fmt"
import"core:os"
main::proc(){fmt.println(`Hello, World!
0
1
2
3
4
5
6
7
8
9`);for a in os.args[1:]{fmt.println(a)}}
```

Sample code: _272b/272c_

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

<details><summary>🥇 Pascal</summary>

Bytes/chars 🥇: _107b/107c_

```Pascal
var i:word;begin
write('Hello, World!'^j);for i:=0to 9do writeLn(i);for i:=1to argc do writeLn(argv[i])end.
```

Sample code: _222b/222c_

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

<details><summary>🥇 Perl</summary>

Bytes/chars 🥇: _33b/33c_

```Perl
say for'Hello, World!',0..9,@ARGV
```

Sample code: _153b/153c_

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

<details><summary>🥇 PHP</summary>

Placeholder: _56/56c_ (Feel free to replace)

```PHP
?>Hello, World!<?for(;;)echo'
',$i>9?~~$argv[++$j]:+$i++
```

Alternative solution: _56b/56c_

```PHP
echo join("
",[~9=>'Hello, World!',...range(0,9)]+$argv)
```

Sample code: _168b/168c_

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

<details><summary>Picat</summary>

Placeholder: _82b/82c_ (Feel free to replace)

```Picat
main(B)=>print("Hello, World!
0
1
2
3
4
5
6
7
8
9
"),foreach(A in B)println(A)end.
```

Sample code: _329b/329c_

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

<details><summary>🥇 PowerShell</summary>

Bytes/chars 🥇: _26b/26c_

Implicit output makes this one pretty simple. Note that implicit output is disabled on the [Quine hole](https://code.golf/quine) specifically, to keep it more interesting.

```PowerShell
'Hello, World!'
0..9
$args
```

Sample code: _162b/162c_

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

<details><summary>🥇 Prolog</summary>

Bytes/chars 🥇: _74b/74c_

```Prolog
main(A):-maplist(writeln,["Hello, World!",0,1,2,3,4,5,6,7,8,9|A]).
:-main.
```

Sample code: _179b/179c_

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

<details><summary>🥇 Python</summary>

Bytes 🥇: _65b/65c_

```Python
import sys
*map(print,["Hello, World!",*range(10)]+sys.argv[1:]),
```

Chars 🥇: _124b/58c_

Check out the "Packers" section of the [Python wiki page](https://code.golf/wiki/langs/python) to see how this was generated from the bytes gold.

```Python
exec(bytes("浩潰瑲猠獹⨊慭⡰牰湩ⱴ≛效汬Ɐ圠牯摬∡⨬慲杮⡥〱崩猫獹愮杲孶㨱⥝‬","u16")[2:])
```

Sample code: _152b/152c_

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

<details><summary>🥇 Qore</summary>

Bytes/chars 🥇: _45b/45c_

```Qore
print(join("
","Hello, World!"+(0..9)+ARGV));
```

Sample code: _171b/171c_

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

<details><summary>🥇 R</summary>

Bytes/chars 🥇: _46b/46c_

```R
write(c("Hello, World!",0:9,commandArgs(T)),1)
```

Sample code: _158b/158c_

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

<details><summary>🥇 Racket</summary>

Bytes/chars 🥇: _72b/72c_

```Racket
(command-line #:args a(map displayln`("Hello, World!",@(range 10),@a))x)
```

The `x` can be any undefined variable name. It causes an error, which prevents the implicit output of the `map` result.

</details>

<details><summary>Raku</summary>

Bytes/chars: _34b/33c_

```
("Hello, World!",^10,@*ARGS)».say
```

Sample code: _96b/96c_

```Raku
# Printing
say 'Hello, World!';

# Looping
.say for ^10;

# Accessing arguments
.say for @*ARGS;
```

</details>

<details><summary>Rebol</summary>

Bytes/chars 🥈: _78b/78c_ (Feel free to replace)

```Rebol
print"Hello, World!"for i 0 9 1[print i]foreach a system/options/args[print a]
```

Sample code: _144b/144c_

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

<details><summary>🥇 Rexx</summary>

Bytes/chars 🥇: _68b/68c_

```Rexx
say"Hello, World!"
do i=0 to 9
say i
end
do i=1 to 99
say arg(i)
end
```

Sample code: _132b/132c_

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

<details><summary>🥇 Rockstar</summary>

Bytes/chars 🥇: _53b/53c_

```Rockstar
join i with "
"say "Hello, World"+"!0123456789"*"
"+i
```

Sample code: _129b/129c_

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

<details><summary>🥇 Ruby</summary>

Bytes/chars 🥇: _28b/28c_

```Ruby
puts'Hello, World!',*0..9,$*
```

Sample code: _135b/135c_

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

<details><summary>Rust</summary>

Bytes/chars 🥈: _103b/103c_

```Rust
fn main(){print!{"Hello, World!
0
1
2
3
4
5
6
7
8
9"}for a in std::env::args().skip(1){print!("
{a}")}}
```

Sample code: _231b/231c_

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

<details><summary>🥇 Scala</summary>

Bytes/chars 🥇: _43b/43c_

```Scala
"Hello, World!"+:(0.to(9)++args)map println
```

Sample code: _127b/127c_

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

<details><summary>🥇 Scheme</summary>

Bytes/chars 🥇: _63b/63c_

```Scheme
(printf"Hello, World!~@{~{
~a~}~}"(iota 10)(cdr(command-line)))
```
The [format string](https://en.wikipedia.org/wiki/Format_(Common_Lisp)) `~@{~{~a~}~}` "flattens" the arguments to `printf`; the outer loop iterates over the arguments, and the inner loop over each argument's contents.

Sample code: _207b/207c_

```Scheme
; Printing
(printf "~a~n" "Hello, World!")

; Looping
(for-each (lambda (i) (display i) (newline)) (iota 10))

; Accessing arguments
(for-each (lambda (arg) (display arg) (newline)) (command-line-arguments))
```

</details>

<details><summary>🥇 sed</summary>

Bytes/chars (Flacky): _30b/30c_

```sed
iHello, World!\n0
:a;1,9=;N;ba
```

Bytes/chars (\*): _44b/44c_

```sed
1s/^/Hello, World!0123456789/
s/[!0-9]/&\n/g
```

(\*): This is the shortest solution with 100% pass rate so far, but it's not 🥇.

Sample code: _330b/330c_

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

<details><summary>🥇 SQL</summary>

Bytes/chars 🥇: _58b/58c_

```SQL
SELECT'Hello, World!
0
1
2
3
4
5
6
7
8
9';SELECT*FROM argv
```

</details>

<details><summary>🥇 Squirrel</summary>

Bytes/chars 🥇: _65b/65c_

```Squirrel
for(x<--2;;)print((++x<0?"Hello, World!":9<x?vargv[x-10]:x)+"\n")
```

Sample code: _173b/173c_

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

<details><summary>🥇 Stax</summary>

Bytes 🥇: _17b/17c_

```Stax
Ar|J`jaH1"jS3!`WP
```

Chars 🥇: _26b/14c_

Written in [PackedStax](https://github.com/tomtheisen/stax/blob/master/docs/packed.md), which can be easily generated using the [online interpreter](https://staxlang.xyz).

```Stax
Θnj∩bÇW♪¬)■φ∟a
```

For an explanation on why this packs to 14c and not 15c, see the Packed Stax subsection in the [wiki](https://code.golf/wiki/langs/stax).

Alternates (that are more idiomatic):

```Stax
ArrE`jaH1"jS3!`Lm
```

```Stax
Ar|J`jaH1"jS3!`Lm
```

Sample code: _76b/76c_

```Stax
`Printing`d
"Hello, World!"P

`Looping`d
0P9R{P}F

`Accessing arguments`d
Lm
```

</details>

<details><summary>🥇 Swift</summary>

Bytes/chars 🥇: _88b/88c_

```Swift
(["Hello, World!"]+(0...9).map{"\($0)"}+CommandLine.arguments[1...]).map{print($0)}
```

Sample code: _160b/160c_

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

<details><summary>🥇 Tcl</summary>

Bytes/chars 🥇: _47b/47c_

```Tcl
puts Hello,\ World!\n[join [lseq 10]\ $argv \n]
```

Sample code: _150b/150c_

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

<details><summary>🥇 TeX</summary>


Bytes/chars 🥇: _77b/77c_

```TeX
Hello, World\let\eject!0123456789\def~{\argv\fam\advance\fam1~ }~
```

Bytes/chars: _80b/80c_

```TeX
\let\eject
Hello, World!0123456789\count0 0\def~{\argv{\count0}~ }~
```

Sample code: _218b/218c_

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

<details><summary>🥇 Uiua</summary>

Bytes/chars 🥇: _39b/31c_

```Uiua
≡&p⊂⇡10↘1&args&p"Hello, World!"
```

Sample code: _88b/80c_

```Uiua
# Printing
&p"Hello, World!"

# Looping
≡&p⇡10

# Accessing arguments
≡&p↘1&args
```

</details>

<details><summary>Umka</summary>

Bytes/chars: _131b/131c_

```Umka
import"std.um";fn main(){std::println("Hello, World!\n0\n1\n2\n3\n4\n5\n6\n7\n8\n9");for i:=1;i<99;i++{std::println(std::argv(i))}}
```

Sample code: _266b/266c_

```Umka
import "std.um"

fn main() {
    // Printing
    std::println("Hello, World!")

    // Looping
    for i := 0; i < 10; i++ {
        printf("%d\n", i)
    }

    // Accessing arguments
    for i := 1; i < std::argc(); i++ {
        std::println(std::argv(i))
    }
}
```

</details>

<details><summary>V</summary>

Bytes/chars 🥈: _70b/70c_ (Feel free to replace)

```
print('Hello, World!
0
1
2
3
4
5
6
7
8
9
'+arguments()[1..].join('
'))
```

Sample code: _162b/162c_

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

<details><summary>Vala</summary>

Bytes/chars 🥈: _86b/86c_

```Vala
void main(string[]a){print("Hello, World!
0
1
2
3
4
5
6
7
8
9
"+"".joinv("
",a[1:]));}
```

Sample code: _264b/264c_

```Vala
int main(string[] args) {
    // Printing
    print("Hello, World!\n");

    // Looping
    for (int i = 0; i < 10; i++)
        print("%d\n", i);

    // Accessing arguments
    foreach (string arg in args[1:])
        stdout.printf("%s\n", arg);

    return 0;
}
```

</details>

<details><summary>🥇 VimL</summary>

Bytes/chars 🥇: _37b/37c_

```VimL
i
Hello, World!
.
pu=range(10)+args
w
```

Alt: _37b/37c_

```Viml
norm"=rang<C-A>10)+args<CR>POHello, World!
x
```

Sample code: _175b/175c_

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

<details><summary>🥇 Vyxal</summary>

Bytes/chars 🥇: _12b/10c_

```Vyxal
kH9ʁJ#?J¨,
```

Sample code: _80b/79c_

```Vyxal
## Printing
"Hello, World!",

## Looping
9ʁ (n,}

## Accessing arguments
#? (,}
```

</details>

<details><summary>🥇 Wren</summary>

Bytes/chars 🥇: _87b/87c_

```Wren
import"os"for Process as p
for(a in["Hello, World!"]+(0..9)+p.arguments)System.print(a)
```

Sample code: _179b/179c_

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

<details><summary>🥇 Zig</summary>

Bytes/chars 🥇: _197b/197c_

```Zig
const s=@import("std");pub fn main(i:s.process.Init)void{for(i.minimal.args.vector)|a|s.debug.print("{s}\n",.{if(a[s.os.linux.dup2(1,2)-2]<48)"Hello, World!\n0\n1\n2\n3\n4\n5\n6\n7\n8\n9"else a});}
```

Sample code: _592b/592c_

```Zig
const std = @import("std");

pub fn main(init: std.process.Init) !void {
    var stdout_buffer: [1024]u8 = undefined;
    var stdout_writer: std.Io.File.Writer
        = .init(.stdout(), init.io, &stdout_buffer);
    const stdout = &stdout_writer.interface;

    // Printing
    try stdout.print("Hello, World!\n", .{});

    // Looping
    for (0..10) |i|
        try stdout.print("{}\n", .{i});

    // Accessing arguments
    const args = try init.minimal.args.toSlice(init.arena.allocator());
    for (args[1..]) |arg|
        try stdout.print("{s}\n", .{arg});

    try stdout.flush();
}
```

</details>

