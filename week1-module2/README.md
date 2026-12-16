# Day 2: Introduction to ABI and Basic Verification Flow

## Contents
1. Layers between a program and the hardware
2. RISC-V registers and the ABI
3. Memory and instruction formats
4. Lab 1: calling assembly from C
5. Lab 2: running the program on an RTL core

## 1. Layers between a program and the hardware

![Layers from application to hardware](images/slide_abi_layers.png)

| Interface | Sits between | What it defines |
| :--- | :--- | :--- |
| API | Application and libraries | Functions and types used in source code, e.g. `printf` from `stdio.h` |
| ABI | Compiled code and the system | Register usage, argument passing, stack layout and system calls |
| ISA | Software and processor | Instructions, registers and addressing modes the processor supports |
| RTL | ISA and silicon | The circuit, described in Verilog, that carries out the instructions |

```text
Application program
      |  API
Standard libraries
      |  ABI
Operating system
      |  ISA
Hardware (RTL)
```

The API keeps **source code** portable. The ABI lets **separately compiled binary code** work together, which is what allows C and assembly to call each other in Lab 1.

The ISA has a *user* part, available to any program, and a *system* (privileged) part, used by the operating system. A program asks the OS for a service through a system call, passing the call number and arguments in registers.

## 2. RISC-V registers and the ABI

The base integer ISA has 32 registers, `x0` to `x31`, so a register field needs 5 bits (2^5 = 32). Register width is called **XLEN**: 32 bits in RV32 and 64 bits in RV64.

![ABI register table](images/slide_registers.png)

Note: the slide lists `t3-t6` as callee-saved. In the RISC-V calling convention they are caller-saved, as in the table below.

| Register | ABI name | Use | Saved by |
| :--- | :--- | :--- | :--- |
| x0 | zero | Always zero | n/a |
| x1 | ra | Return address | Caller |
| x2 | sp | Stack pointer | Callee |
| x3 | gp | Global pointer | n/a |
| x4 | tp | Thread pointer | n/a |
| x5-x7 | t0-t2 | Temporaries | Caller |
| x8 | s0 / fp | Saved register / frame pointer | Callee |
| x9 | s1 | Saved register | Callee |
| x10-x11 | a0-a1 | Arguments and return values | Caller |
| x12-x17 | a2-a7 | Arguments | Caller |
| x18-x27 | s2-s11 | Saved registers | Callee |
| x28-x31 | t3-t6 | Temporaries | Caller |

## 3. Memory and instruction formats

### Little-endian addressing
RISC-V normally stores the least significant byte at the lowest address. The 64-bit value `0x721F494C588CBDBF`, stored at address 0, is laid out like this:

| Address | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :--- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| Byte | BF | BD | 8C | 58 | 4C | 49 | 1F | 72 |

![Byte-addressed memory and registers](images/slide_memory.png)

Each doubleword takes 8 bytes, so they start at addresses 0, 8, 16 and so on. With `x23 = 0`, `ld x8, 16(x23)` loads the third doubleword into `x8`.

### Instruction formats
These base instructions are 32 bits wide, and the register fields stay in the same bit positions across formats.

![I, R and S instruction formats](images/slide_formats.png)

| Type | [31:25] | [24:20] | [19:15] | [14:12] | [11:7] | [6:0] |
| :--- | :-- | :-- | :-- | :-- | :-- | :-- |
| R | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |

| Instruction | Type | Meaning | Encoding |
| :--- | :-- | :--- | :--- |
| `ld x8, 16(x23)` | I | Load 8 bytes from x23+16 into x8 | `0x010BB403` |
| `add x8, x24, x8` | R | x8 = x24 + x8 | `0x008C0433` |
| `sd x8, 8(x23)` | S | Store x8 at x23+8 | `0x008BB423` |

## 4. Lab 1: calling assembly from C

`main()` passes `0` in `a0` and `count + 1 = 10` in `a1` to the assembly function `load`, which returns the sum in `a0`. Inside `load`, `a4` holds the sum, `a3` the counter and `a2` the limit. The loop adds 0 to 9, giving 45.

![Flowchart of the assembly routine](images/slide_flowchart.png)

```bash
git clone https://github.com/kunalg123/riscv_workshop_collaterals.git
cd riscv_workshop_collaterals/labs
sed -i 's/count = 2;/count = 9;/' 1to9_custom.c
cp 1to9_custom.c 1to9custom.c
cat 1to9custom.c load.S
```
![Setup and source files](images/01_setup_sources.png)

```bash
riscv64-unknown-elf-gcc -o 1to9custom.o 1to9custom.c load.S
spike pk 1to9custom.o
```
![Spike output](images/02_spike_output.png)

### Disassembly
```bash
riscv64-unknown-elf-objdump -d 1to9custom.o | less
```

**`_start`** runs before `main`. It sets `gp`, clears the `.bss` section with `memset`, sets up library init and exit routines, loads `argc` and `argv`, then calls `main`.

![_start](images/03_objdump_start.png)

**`main`** saves `ra` and `s0` on the stack, puts the arguments in `a0` and `a1`, calls `load` with `jal`, and passes the result to `printf`.

![main](images/04_objdump_main.png)

**`load`** matches the assembly source. Some instructions are 2 bytes long because the assembler used compressed forms.

![load](images/05_objdump_load.png)

## 5. Lab 2: running the program on an RTL core

Here the program runs on **PicoRV32**, a RISC-V core written in Verilog. `rv32im.sh` compiles the code, converts it to hex files and simulates it with Icarus Verilog. The testbench loads the hex into memory and prints any character written to address `0x10000000`.

![RTL simulation flow](images/slide_rtl_flow.png)

```bash
chmod +x rv32im.sh
./rv32im.sh
```

### Problem: only `TRAP` was printed
![Only TRAP](images/06_rtl_trap_only.png)

**Cause:** the program is compiled for `rv32im`, which includes multiply and divide, but the testbench left PicoRV32's `ENABLE_MUL` and `ENABLE_DIV` at their default of 0. An unsupported instruction makes the core trap, most likely one inside `printf`.

**Fix:**
```bash
sed -i 's/\.COMPRESSED_ISA(1)/.COMPRESSED_ISA(1), .ENABLE_MUL(1), .ENABLE_DIV(1)/' testbench.v
grep -n "ENABLE_" testbench.v
./rv32im.sh
```
![Correct output](images/07_rtl_fixed.png)

The final `TRAP` is expected: the program ends with `ebreak`.

### Firmware hex files
```bash
head -20 firmware.hex
grep -n "@" firmware.hex
head -10 firmware32.hex
```
![Hex files](images/08_firmware_hex.png)

- `@00000000` is the startup code from `start.S`, which clears the registers and sets the stack pointer.
- `@00010000` is where the main program and library code begin.
- `firmware.hex` lists single bytes (`93 00 00 00`). `firmware32.hex` holds 32-bit words (`00000093`, which is `addi x1, x0, 0`), showing little-endian order.

## Conclusion
The same C and assembly program gave a sum of 45 on the Spike instruction-set simulator and on the PicoRV32 RTL core. The RTL run also showed that the compiler's target ISA must match what the hardware actually implements.
