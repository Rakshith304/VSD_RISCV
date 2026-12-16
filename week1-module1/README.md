# RISC-V Practical on GitHub Codespaces

My practical submission, following the same layout as the course Codespace repo:
`.devcontainer/`, `images/`, `samples/`, `README.md`.

---

# Part A. Theory

## 1. System layers and the ISA

C/C++/Java source is translated by the **compiler** into instructions, the **assembler** turns them into binary (machine code), and the hardware executes it. The **Instruction Set Architecture (ISA)** is the abstract interface between software and hardware.

![System layers and ISA](images/theory1-system-layers-isa.png)

## 2. RV64 instruction groups and ABI

Pseudo instructions, base integer (RV64I), multiply (RV64M), single/double floating point (RV64F and RV64D), the Application Binary Interface (ABI), and memory allocation with the stack pointer.

![RV64 extensions and ABI](images/theory2-rv64-extensions-abi.png)

## 3. The `lui` instruction

`lui` (load upper immediate) puts a 20-bit immediate in bits 31:12 of the destination register `rd`, and the result is sign-extended to 64 bits (e.g. `lui a0, 0x32143` gives `x10 = 0x0000000032143000`).

![lui instruction](images/theory3-lui-instruction.png)

## 4. Bit patterns and data sizes

8 bits = byte, 4 bytes = word, 8 bytes = doubleword. An n-bit field has 2^n patterns, i.e. values 0 to 2^n - 1 (2 bit: 0-3, 3 bit: 0-7, 4 bit: 0-15).

![Bit patterns](images/theory4-bit-patterns.png)

## 5. Unsigned and signed numbers

A RISC-V doubleword holds 0 to 2^64 - 1 as unsigned. For signed numbers the MSB is 0 for positive and 1 for negative (two's complement, "invert + 1").

![Signed numbers](images/theory5-signed-numbers.png)

## 6. Data types, size and format specifier

| Data type | Memory (bytes) | Format specifier |
|---|---|---|
| unsigned int | 4 | %u |
| int | 4 | %d |
| unsigned long long int | 8 | %llu |
| long long int | 8 | %lld |

![Data type table](images/theory6-datatype-table.png)

---

# Part B. Practical

## Setup: noVNC desktop terminal

A Linux desktop inside the Codespace (PORTS tab, port 6080, `vnc_lite.html`) with a terminal opened on it.

![noVNC desktop](images/novnc-desktop-terminal.png)

All commands below are run from:

```
cd /workspaces/vsd-riscv2/samples
```

## Lab 0. sum1ton.c on native GCC and on RISC-V (Spike)

```
gcc sum1ton.c
./a.out
riscv64-unknown-elf-gcc -o sum1ton.o sum1ton.c
spike pk sum1ton.o
```

Output (both): `Sum from 1 to 9 is 45`

![sum1ton run](images/lab0-sum1ton-run.png)

## Lab 1. C program calling a RISC-V assembly function

Files: `1ton_custom.c`, `load.S`

```
riscv64-unknown-elf-gcc -o custom.elf 1ton_custom.c load.S
spike pk custom.elf
```

Output: `Sum of number from 1 to 2 is 3`

![Lab 1 run](images/lab1-custom-asm-run.png)

## Lab 2. Maximum unsigned 64-bit integer

File: `unsignedhighest.c` (`max = ~0ULL`, printed with `%llu`)

```
riscv64-unknown-elf-gcc -o unsignedhighest.o unsignedhighest.c
spike pk unsignedhighest.o
```

Output: `Maximum unsigned 64-bit integer = 18446744073709551615`

![Lab 2 run](images/lab2-unsigned-64bit-run.png)

## Lab 3. Highest and lowest values of C data types

File: `datatypes.c` (uses `<limits.h>` and `<float.h>`)

```
riscv64-unknown-elf-gcc -o datatypes.o datatypes.c
spike pk datatypes.o
```

Output:

```
char               : 0 to 255
unsigned char      : 0 to 255
short              : -32768 to 32767
unsigned short     : 0 to 65535
int                : -2147483648 to 2147483647
unsigned int       : 0 to 4294967295
long               : -9223372036854775808 to 9223372036854775807
unsigned long      : 0 to 18446744073709551615
long long          : -9223372036854775808 to 9223372036854775807
unsigned long long : 0 to 18446744073709551615
float              : 1.175494e-38 to 3.402823e+38
double             : 2.225074e-308 to 1.797693e+308
```

Notes:
- On RISC-V, plain `char` is unsigned (0 to 255).
- For `float` and `double`, `FLT_MIN` and `DBL_MIN` are the smallest positive normal values. The most negative values are `-FLT_MAX` and `-DBL_MAX`.

![Lab 3 run](images/lab3-datatypes-run.png)
