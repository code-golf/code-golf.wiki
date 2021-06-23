# Transferring values between registers
The shortest way to move a value from one 64-bit register to another is using `push` and `pop`:
```
push %rax; pop %rsi    # 50 5E
```
For any registers except `%r8`-`%r15` (for which an additional REX byte is required), this will result in a 2-byte encoding.

If the registers are 32-bit and one of them is `%eax`, this may be shortened to a single byte with an `xchg` instruction:
```
xchg %eax, %esi    # 96
```

# Avoiding the REX prefix
An additional byte called the REX prefix is added in certain encodings. It can be easily identified, as it always has the form `4X` (where `X` is between 0 and F). It provides auxiliary information about the registers used in an instruction. You should usually seek to avoid it.

The following cases cause a REX prefix to appear:

* Usage of the `%r8`-`%r15` registers
* Usage of the `%spl`, `%bpl`, `%sil` and `%dil` registers
* Usage of 64-bit registers/values (except in certain instructions, such as `push` and `pop`)

## Avoiding the word-size prefix
Additionally, instructions that use 16-bit registers entail the encoding of a `66` prefix; for this reason they should generally be avoided.

# Use the `%al` register for arithmetic operations with immediates
For arithmetic instructions (e.g. `add`, `sub`, `and`, `or`, `xor`), the 8-bit size form of the instruction with an immediate and a register (e.g. `add $4, %cl`, `xor $20, %bl`), is 1 byte shorter if the register being used is `%al`.
```
add $1, %cl    # 80 C1 01
add $1, %bl    # 80 C3 01
add $1, %al    # 04 01
```

# Placing a 1 value into a register
In holes that have no arguments, the value at the top of the stack (argc) has the value 1. This makes it convenient to `pop` into registers where this value is significant (typically `%rdi`, as it's used for `write` syscalls as the file descriptor).

# Using argv[0] as memory
The second value from the top of the stack holds a pointer to `argv[0]`, which is a string containing the program's name (in DefAssembler this is always `/tmp/asm`). This memory area can be used for relatively small memory operations, such as printing numbers.
```
pop %rdi                # 5F
pop %rsi                # 5E

movl $'Heyo', (%rsi)    # C7 06 48 65 79 6F
mov $4, %dl             # B2 04
mov $1, %al             # B0 01
syscall                 # 0F 05
```

# Zeroing registers
The shortest way to set a register's value to 0 is `xor`ing or `sub`ing it with itself, as in:
```
xor %ecx, %ecx    # 31 C9
sub %eax, %eax    # 29 C0
```
Note that specifying a 64-bit size in this case has no effect; writing to a 32-bit size register will always set the top 32 bits of that register's 64-bit counterpart to 0.

## Zeroing `%edx`
The `%edx` value is a special case; it can be zeroed using a single byte instruction, namely `cltd`, if the value in `%eax` is non-negative (if it is negative, `%edx` will be set to -1). This is especially useful before performing a `div` instruction, where the value in `%edx` may affect the result of the operation.

# Placing values divisible by 256 in 16-bit size registers
Occasionally, it is useful to place values divisible by 256 (or just arbitrary large values) in certain registers. This can be made shorter by writing to the register's high-byte part.

Instead of:
```
mov $512, %cx    # 66 B9 00 02
```
Use:
```
mov $2, %ch    # B5 02
```