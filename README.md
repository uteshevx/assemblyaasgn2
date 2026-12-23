# Assignment 2 — Register and Memory Operations Analyzer

## A. Project Overview

This project demonstrates how the x86-64 processor works with registers, memory, processor flags and individual bits. The program is written in NASM assembly and tested using the SASM debugger. Its purpose is to understand how instructions change the processor state rather than simply print results.

The program loads values into registers, demonstrates register relationships and addressing modes, performs arithmetic and bitwise operations, and stores memory results for inspection.

The `.data` section contains initialized variables, `.bss` reserves space for results, and `.text` contains executable instructions. `db`, `dw` and `dq` define 1, 2 and 8 bytes respectively. `resb` and `resq` reserve bytes and quadwords.

![Initial memory values](docs/screenshots/11initial.png)

## B. Register Organization

### General-purpose registers

General-purpose registers store values, addresses and intermediate results. RAX is commonly used for arithmetic, RBX as a base register, RCX as a counter or index, and RDX for additional data. They can also be used for other general calculations.

| 64-bit | 32-bit | 16-bit | High 8-bit | Low 8-bit |
|---|---|---|---|---|
| RAX | EAX | AX | AH | AL |
| RBX | EBX | BX | BH | BL |
| RCX | ECX | CX | CH | CL |
| RDX | EDX | DX | DH | DL |

The 32-bit and 16-bit registers represent the lower parts of the corresponding 64-bit register. AL represents bits 0–7, while AH represents bits 8–15. The same organization applies to the other three register families.

### Register assignment

```asm
mov rax, [value_a]
mov rbx, [value_b]
mov rcx, [value_c]
mov al, [byte_data]
mov dx, [word_data]
```

RAX initially receives 100. RBX receives 250 and RCX receives 500. Writing `0x3A` to AL changes the low byte of RAX, so RAX becomes 58 in this experiment. DX receives `0x1234` (4660), while the upper bits of RDX remain unchanged.

![Register assignment](docs/screenshots/10registerasgn.png)

### Register relationships

| Instruction | RAX after execution |
|---|---|
| `mov rax, 0x123456789ABCDEF0` | `0x123456789ABCDEF0` |
| `mov al, 0x55` | `0x123456789ABCDE55` |
| `mov ax, 0x1122` | `0x123456789ABC1122` |
| `mov eax, 0xAABBCCDD` | `0x00000000AABBCCDD` |

Initially, EAX is `0x9ABCDEF0`, AX is `0xDEF0`, AH is `0xDE` and AL is `0xF0` (derived from the initial RAX value). Writing to AL changes only 8 bits, and writing to AX changes only 16 bits. Writing to EAX changes the lower 32 bits and automatically clears the upper 32 bits of RAX. This is a rule of the x86-64 architecture for 32-bit general-purpose register writes.

![Initial RAX](docs/screenshots/01raxinitial.png)

![After writing AL](docs/screenshots/02raxinitial.png)

![After writing AX](docs/screenshots/03raxinitial.png)

![After writing EAX](docs/screenshots/04raxinitial.png)

The following screenshots show the smaller register parts after the register and immediate addressing instructions. BL and AL are displayed as -6 because the debugger interprets `0xFA` as a signed byte. DH is 18 because the high byte of `0x1234` is `0x12`.

![Register relationships](docs/screenshots/13relationships.png)

![High and low register parts](docs/screenshots/14regparts.png)

### Special-purpose and segment registers

| Register | Purpose |
|---|---|
| RIP | Holds the address of the next instruction to execute. |
| RFLAGS | Stores processor status and control flags; SASM displays EFLAGS. |
| RSP | Points to the top of the stack. |
| RBP | Can serve as a reference point for a stack frame. |
| CS | Identifies the code segment. |
| DS | Traditionally identifies the data segment. |
| SS | Traditionally identifies the stack segment. |
| ES | Traditionally identifies an extra data segment. |

In 64-bit mode, traditional segmentation is mostly disabled for ordinary memory addressing. The program does not modify segment registers. RIP changes as instructions execute; for example, the debugger shows `0x40150C` at register assignment and `0x40152E` at the next addressing experiment. These addresses can vary between builds. The program saves RBP and RBX using `push` and restores them using `pop` before returning.

![Special-purpose registers](docs/screenshots/10registerasgn.png)

## C. Addressing Modes

Addressing modes describe how an instruction obtains its operand.

### Register and immediate addressing
- `mov rax, rbx`: RAX is the destination operand,
  and RBX is the source operand.
- `mov rcx, 100`: RCX is the destination operand,
  and 100 is the source operand.
- `mov rdx, 0x1234`: RDX is the destination operand,
  and 0x1234 is the source operand.

```asm
mov rax, rbx
mov rcx, 100
mov rdx, 0x1234
```

Register addressing copies a value directly from another register. Immediate addressing uses a constant written in the instruction. After these instructions, RAX and RBX contain 250, RCX contains 100, and RDX contains 4660.

![Register and immediate addressing](docs/screenshots/12immediate.png)

### Memory addressing

The array `numbers dq 10, 20, 30, 40, 50` contains five elements of 8 bytes each. Array indexing starts at zero.

- Direct memory addressing: `mov rax, [numbers]` reads the first element using its label.
- Register indirect addressing: `lea rbx, [numbers]` loads the address of the array, and `mov rax, [rbx]` reads the value at that address.
- Based-indexed addressing: `mov rax, [rbx + rcx*8]` uses a base address and a scaled index.
- Base plus displacement addressing: `mov rax, [rbx + 8]` reads an element at a fixed byte offset from the base.

The general effective address formula is `base + index * scale + displacement`. The base is the starting address, the index selects an element, the scale is the multiplier (8 for this array), and the displacement is a constant byte offset. `LEA` calculates an address without reading the value stored there.

| Result variable | Address expression | Actual result |
|---|---|---:|
| direct_result | `[numbers]` | 10 |
| indirect_result | `[rbx]` | 10 |
| indexed_result | `[rbx + 2*8]` | 30 |
| second_result | `[rbx + 8]` | 20 |
| third_result | `[rbx + 16]` | 30 |
| fifth_result | `[rbx + 4*8]` | 50 |

For example, the fifth element is at offset 32 bytes because its index is 4. Both the fixed offset and scaled index methods can access the same element when they calculate the same address.

![Memory addressing results](docs/screenshots/05addressing.png)

## D. Processor Flags

- ZF (Zero Flag): set when the result is zero.
- CF (Carry Flag): indicates unsigned carry in addition or borrow in subtraction.
- SF (Sign Flag): copies the most significant bit of the result.
- OF (Overflow Flag): indicates that a signed arithmetic result is outside the representable range.

| Operation | Result | ZF | CF | SF | OF |
|---|---|---:|---:|---:|---:|
| 25 - 25 (64-bit) | `0x0` | 1 | 0 | 0 | 0 |
| 3 - 5 (16-bit) | `0xFFFE` | 0 | 1 | 1 | 0 |
| 127 + 1 (8-bit) | `0x80` | 0 | 0 | 1 | 1 |

### Zero Flag

Subtracting 25 from 25 produces zero, so ZF becomes 1. The debugger shows EFLAGS = `0x246`.

![Zero Flag](docs/screenshots/06zeroflag.png)

### Carry and Sign Flags

Subtracting 5 from 3 in AX produces -2 in signed 16-bit representation (`0xFFFE`). CF is set because unsigned subtraction requires a borrow. SF is set because the highest bit is 1. OF is clear because -2 fits in a signed 16-bit register. The debugger shows EFLAGS = `0x293`; the AX result is calculated from the instruction, while the screenshot confirms the flags.

![Carry and Sign Flags](docs/screenshots/07carrysign.png)

### Overflow Flag

The signed 8-bit range is -128 to 127. Adding 1 to 127 produces the bit pattern `0x80`, which represents -128 as a signed byte. OF and SF are set, but CF is clear because 128 fits in an unsigned byte. The debugger shows EFLAGS = `0xA92`. RAX is `0xFF80` because only AL was modified.

![Overflow Flag](docs/screenshots/08overflow.png)

Signed overflow and unsigned carry are different conditions. The same bit pattern can have different signed and unsigned meanings. MOV does not change arithmetic flags, so breakpoints after arithmetic instructions allow the flags to be inspected before another operation changes them.

## E. Bitwise Operations

The operands are `bit_a = 0x3C` (00111100) and `bit_b = 0x0F` (00001111). Each operation uses AL, an 8-bit register, and saves its result in a byte variable in `.bss`.

| Operation | Operand A | Operand B | Result (binary) | Result (hex) | Unsigned decimal |
|---|---|---|---|---|---:|
| AND | `00111100` | `00001111` | `00001100` | `0x0C` | 12 |
| OR | `00111100` | `00001111` | `00111111` | `0x3F` | 63 |
| XOR | `00111100` | `00001111` | `00110011` | `0x33` | 51 |
| NOT | `00111100` | — | `11000011` | `0xC3` | 195 |

### AND

AND sets a result bit to 1 only when both corresponding operand bits are 1. Bits 2 and 3 remain set (counting from bit 0). AND can be used to mask selected bits.

![AND result in AL](docs/screenshots/15and.png)

### OR

OR sets a result bit to 1 when at least one corresponding operand bit is 1. Bits 0 through 5 are set. OR can be used to enable selected bits.

![OR result in AL](docs/screenshots/16or.png)

### XOR

XOR sets a result bit to 1 when the corresponding bits are different. Bits 0, 1, 4 and 5 differ in this example. XOR can be used to toggle bits.

![XOR result in AL](docs/screenshots/17xor.png)

### NOT

NOT inverts every bit of its single operand. The result is `0xC3`, which is 195 unsigned or -61 signed. NOT does not modify processor flags because the x86 instruction is defined to leave them unchanged. AND, OR and XOR update ZF, SF and PF, clear CF and OF, and leave AF undefined.

![NOT result in AL](docs/screenshots/18not.png)

### Final memory verification

![Bitwise results in memory](docs/screenshots/09bitwise.png)

All four stored results match the expected bit patterns. The debugger must read these variables as bytes, not doublewords, because each result occupies only one byte.

## F. Instructions to Compile and Run

**Environment:** SASM on Windows, NASM assembler, x86-64 mode, and the SASM debugger.

**Source file:** `src/assembly2.asm`.

1. Open SASM and select NASM and x64 mode in the build settings.
2. Open `src/assembly2.asm`.
3. Select Build and Run (F9) to assemble and execute the program.
4. Start debugging and set breakpoints after the instructions you want to inspect.
5. Open the Registers and Memory panels. Use quadword (`q`) for `dq` and `resq` variables, word (`w`) for `dw`, and byte (`b`) for `db` and `resb` variables. For `numbers`, set the array size to 5.
6. Stop at `nop` near the end to inspect the final memory results before the program returns.

The program was successfully built and executed in SASM. It does not print output because its results are inspected through registers and memory. `xor eax, eax` sets the return value to zero before the saved registers are restored and `ret` returns control to the caller.

## G. Reflection

During this assignment, I learned how different register sizes are connected and how changing a smaller register affects the larger one. I also learned how addressing modes allow the processor to access memory using labels, addresses, indexes and offsets. Understanding processor flags helped me see the difference between signed overflow and unsigned carry and how these flags can be used for conditional decisions.

Bitwise operations are useful for masking, setting, toggling and inverting individual bits. One challenge I encountered was selecting the correct data size in the debugger. When I inspected byte variables as doublewords, the displayed values included neighboring bytes. After selecting the byte type, the results were correct. I also learned why the same binary value can appear as a positive unsigned number or a negative signed number.
