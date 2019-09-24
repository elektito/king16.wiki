# Overview

The KING16 CPU has four three 16-bit registers: A, X and Y. "A" is the accumulator while X and Y are used for indexing. There's also a status register which can only be indirectly manipulated or read.

The status register is 16 bits and has the following bits:

(MSB) RRRRRRRR - NVRBRIZC (LSB)

 - R: Reserved
 - N: Negative
 - V: Overflow
 - B: Break. Set during interrupt handling, only if the interrupt was caused by a BRK instruction.
 - I: Interrupts Disabled
 - Z: Zero
 - C: Carry

The following addressing modes are supported:

 - Implied: The address is implied by the instruction.
 - Register: The source and/or destination is a register.
 - Immediate: The source is an immediate value in the instruction.
 - Short Relative: The address is an 8-bit singed value relative to the branch instruction.
 - Absolute: A 16-bit absolute address.
 - Zero Page: An 8-bit absolute address (the first 256 bytes of memory).
 - Indirect: A 16-bit address is read from a specified location is read and used.
 - Absolute Indexed: An absolute 16-bit value plus either X or Y register.
 - Zero Page Indexed: An absolute 8-bit value plus the low byte of either X or Y register.
 - Indexed Indirect: The X or Y register added to a 16-bit value in the instruction and used as an address.
 - Indirect Indexed: A 16-bit address is read from a specified location, then either X or Y is added to it and the result is used as an address.

# Reset Procedure

Upon receiving a reset singal, the processor performs the following:

 - Initializes all registers to zero.
 - Jumps to the address stored in the $defe (LSB) and $deff (MSB) locations.

# Interrupt Procedure

Upon receiving an interrupt signal or executing the BRK instruction, the processor performs the following:

 - Current instruction execution is completed, and program counter is advanced.
 - If the interrupt source is external (as opposed to a BRK instruction) and the I status flag is set, nothing is done.
 - The address of the interrupt handler routine is read from $defc (LSB) and $defd (MSB) bytes.
 - The current value of the program countered is pushed on the stack.
 - The current value of the status register is pushed on the stack.
 - A jump is executed to the interrupt handler routine.

# Instruction Set

## ADC
Add memory value to "A", plus carry.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | ADC #value     | 01     | 3    |
| Zero Page             | ADC $10        | 02     | 2    |
| Zero Page Indexed (X) | ADC ($10), X   | 03     | 2    |
| Absolute              | ADC $0800      | 04     | 3    |
| Absolute Indexed (X)  | ADC ($0800), X | 05     | 3    |
| Absolute Indexed (Y)  | ADC ($0800), Y | 06     | 3    |
| Indexed Indirect (X)  | ADC ($0800,X)  | 07     | 3    |
| Indirect Indexed (Y)  | ADC ($0800), Y | 08     | 3    |

Status flags affected: N, Z, C, V

## AND
AND memory value with "A".

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | AND #value     | 09     | 3    |
| Zero Page             | AND $10        | 0A     | 2    |
| Zero Page Indexed (X) | AND ($10), X   | 0B     | 2    |
| Absolute              | AND $0800      | 0C     | 3    |
| Absolute Indexed (X)  | AND ($0800), X | 0D     | 3    |
| Absolute Indexed (Y)  | AND ($0800), Y | 0E     | 3    |
| Indexed Indirect (X)  | AND ($0800,X)  | 0F     | 3    |
| Indirect Indexed (Y)  | AND ($0800), Y | 10     | 3    |

Status flags affected: N, Z

## ASL
Shift value to left for one bit. The left-most bit is transferred to the C (carry) flag. Right most bit becomes zero.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Accumulator           | ASL A          | 11     | 1    |
| Zero Page             | ASL $10        | 12     | 2    |
| Zero Page Indexed (X) | ASL ($10), X   | 13     | 2    |
| Absolute              | ASL $0800      | 14     | 3    |
| Absolute Indexed (X)  | ASL ($0800), X | 15     | 3    |

Status flags affected: N, Z, C

## BCC
Branch on carry clear.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BCC $20        | 16     | 2    |

Status flags affected: (none)

## BCS
Branch on carry set.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BCS $20        | 17     | 2    |

Status flags affected: (none)

## BEQ
Branch on result zero.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BEQ $20        | 18     | 2    |

Status flags affected: (none)

## BMI
Branch on result negative (minus).

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BMI $20        | 19     | 2    |

Status flags affected: (none)

## BNE
Branch on result not zero.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BNE $20        | 1A     | 2    |

Status flags affected: (none)

## BPL
Branch on result positive (plus).

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BPL $20        | 1B     | 2    |

Status flags affected: (none)

## BRK
Break. Triggers an interrupt routine.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Implied  | BRK            | 1C     | 1    |

Status flags affected: I

## BVC
Branch on overflow clear.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BVC $20        | 1D     | 2    |

Status flags affected: (none)

## BVS
Branch on overflow set.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Relative | BVS $20        | 1E     | 2    |

Status flags affected: (none)

## CLC
Clear Carry flag.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Implied  | CLC            | 1F     | 1    |

Status flags affected: C

## CLI
Clear Interrupt Disabled bit.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Implied  | CLI            | 20     | 1    |

Status flags affected: I

## CLV
Clear Overflow flag.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Implied  | CLV            | 21     | 1    |

Status flags affected: V

## CMP
Compare memory value with "A". This instruction actually performs a subtraction (unsigned) but the result is ignored. Only status flags are affected.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | CMP #value     | 22     | 3    |
| Zero Page             | CMP $10        | 23     | 2    |
| Zero Page Indexed (X) | CMP ($10), X   | 24     | 2    |
| Absolute              | CMP $0800      | 25     | 3    |
| Absolute Indexed (X)  | CMP ($0800), X | 26     | 3    |
| Absolute Indexed (Y)  | CMP ($0800), Y | 27     | 3    |
| Indexed Indirect (X)  | CMP ($0800,X)  | 28     | 3    |
| Indirect Indexed (Y)  | CMP ($0800), Y | 29     | 3    |

 Status flags affected: N, Z, C

## CPX
Compare memory value with the value of the X register.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | CPX #value     | 2A     | 3    |
| Zero Page             | CPX $10        | 2B     | 2    |
| Absolute              | CPX $0800      | 2C     | 3    |

Status flags affected: N, Z, C

## CPY
Compare memory value with the value of the Y register.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | CPY #value     | 2D     | 3    |
| Zero Page             | CPY $10        | 2E     | 2    |
| Absolute              | CPY $0800      | 2F     | 3    |

Status flags affected: N, Z, C

## DEC
Decrement memory value by one.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Zero Page             | DEC $10        | 30     | 2    |
| Zero Page Indexed (X) | DEC ($10), X   | 31     | 2    |
| Absolute              | DEC $0800      | 32     | 3    |
| Absolute Indexed (X)  | DEC ($0800), X | 33     | 3    |

Status flags affected: N, Z

## DEX
Decrement the value of the X register by one.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | DEX        | 34     | 1    |

Status flags affected: N, Z

## DEY
Decrement the value of the Y register by one.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | DEY        | 35     | 1    |

Status flags affected: N, Z

## INC
Increment memory value by one.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Zero Page             | INC $10        | 36     | 2    |
| Zero Page Indexed (X) | INC ($10), X   | 37     | 2    |
| Absolute              | INC $0800      | 38     | 3    |
| Absolute Indexed (X)  | INC ($0800), X | 39     | 3    |

Status flags affected: N, Z

## INX
Increment the value of the X register by one.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | INX        | 3A     | 1    |

Status flags affected: N, Z

## INY
Increment the value of the Y register by one.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | INY        | 3B     | 1    |

Status flags affected: N, Z

## JMP
Jump to new location.

Addressing modes:

| Mode     | Syntax      | Opcode | Size |
|----------|-------------|--------|------|
| Absolute | JMP $0800   | 3C     | 3    |
| Indirect | JMP ($0800) | 3D     | 3    |

Status flags affected: (none)

## JSR
Jump to sub-routine. Jumps to the new location, saving the return address on the stack.

Addressing modes:

| Mode     | Syntax      | Opcode | Size |
|----------|-------------|--------|------|
| Absolute | JSR $0800   | 3E     | 3    |

Status flags affected: (none)

## LDA
Load "A" with memory value.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | LDA #value     | 3F     | 3    |
| Zero Page             | LDA $10        | 40     | 2    |
| Zero Page Indexed (X) | LDA ($10), X   | 41     | 2    |
| Absolute              | LDA $0800      | 42     | 3    |
| Absolute Indexed (X)  | LDA ($0800), X | 43     | 3    |
| Absolute Indexed (Y)  | LDA ($0800), Y | 44     | 3    |
| Indexed Indirect (X)  | LDA ($0800,X)  | 45     | 3    |
| Indirect Indexed (Y)  | LDA ($0800), Y | 46     | 3    |

Status flags affected: N, Z

## LDX
Load the X register with memory value.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | LDX #value     | 3F     | 3    |
| Zero Page             | LDX $10        | 40     | 2    |
| Zero Page Indexed (Y) | LDX ($10), Y   | 41     | 2    |
| Absolute              | LDX $0800      | 42     | 3    |
| Absolute Indexed (Y)  | LDX ($0800), Y | 44     | 3    |

Status flags affected: N, Z

## LDY
Load the Y register with memory value.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | LDY #value     | 45     | 3    |
| Zero Page             | LDY $10        | 46     | 2    |
| Zero Page Indexed (X) | LDY ($10), X   | 47     | 2    |
| Absolute              | LDY $0800      | 48     | 3    |
| Absolute Indexed (X)  | LDY ($0800), X | 49     | 3    |

Status flags affected: N, Z

## LSR
Shift value to right for one bit. The right-most bit is transferred to the C (carry) flag. Left most bit becomes zero.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Accumulator           | LSR A          | 4A     | 1    |
| Zero Page             | LSR $10        | 4B     | 2    |
| Zero Page Indexed (X) | LSR ($10), X   | 4C     | 2    |
| Absolute              | LSR $0800      | 4D     | 3    |
| Absolute Indexed (X)  | LSR ($0800), X | 4E     | 3    |

Status flags affected: Z, C

## NOP
No operation.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | NOP        | 4F     | 1    |

Status flags affected: (none)

## ORA
ORA memory value with "A".

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | ORA #value     | 50     | 3    |
| Zero Page             | ORA $10        | 51     | 2    |
| Zero Page Indexed (X) | ORA ($10), X   | 52     | 2    |
| Absolute              | ORA $0800      | 53     | 3    |
| Absolute Indexed (X)  | ORA ($0800), X | 54     | 3    |
| Absolute Indexed (Y)  | ORA ($0800), Y | 55     | 3    |
| Indexed Indirect (X)  | ORA ($0800,X)  | 56     | 3    |
| Indirect Indexed (Y)  | ORA ($0800), Y | 57     | 3    |

Status flags affected: N, Z

## PHA
Push "A" on stack.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | PHA        | 58     | 1    |

Status flags affected: (none)

## PHP
Push processor status flags on stack.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | PHP        | 59     | 1    |

Status flags affected: (none)

## PLA
Pull accumulator from stack.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | PLA        | 5A     | 1    |

Status flags affected: N, Z

## PLP
Pull processor status flags from stack.

Addressing modes:

| Mode    | Syntax     | Opcode | Size |
|---------|------------|--------|------|
| Implied | PLP        | 5B     | 1    |

Status flags affected: (from stack)

## ROL
Shift value to left for one bit. The value of the carry bit is transferred to the right-most bit while the value of the left-most bit is transferred to the carry flag.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Accumulator           | ROL A          | 5C     | 1    |
| Zero Page             | ROL $10        | 5D     | 2    |
| Zero Page Indexed (X) | ROL ($10), X   | 5E     | 2    |
| Absolute              | ROL $0800      | 5F     | 3    |
| Absolute Indexed (X)  | ROL ($0800), X | 60     | 3    |

Status flags affected: N, Z, C

## ROR
Shift value to right for one bit. The value of the carry bit is transferred to the left-most bit while the value of the right-most bit is transferred to the carry flag.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Accumulator           | ROR A          | 61     | 1    |
| Zero Page             | ROR $10        | 62     | 2    |
| Zero Page Indexed (X) | ROR ($10), X   | 63     | 2    |
| Absolute              | ROR $0800      | 64     | 3    |
| Absolute Indexed (X)  | ROR ($0800), X | 65     | 3    |

Status flags affected: N, Z, C

## RTI
Return from interrupt routine. The values of the status register and program counter are restored from the stack.

Addressing modes:

| Mode    | Syntax       | Opcode | Size |
|---------|--------------|--------|------|
| Implied | RTI          | 66     | 1    |

Status flags affected: (from stack)

## RTS
Return from sub-routine. The value program counter is restored from the stack.

Addressing modes:

| Mode    | Syntax       | Opcode | Size |
|---------|--------------|--------|------|
| Implied | RTI          | 67     | 1    |

Status flags affected: (none)

## SBC
Subtract memory value from "A", with borrow.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | SBC #value     | 68     | 3    |
| Zero Page             | SBC $10        | 69     | 2    |
| Zero Page Indexed (X) | SBC ($10), X   | 6A     | 2    |
| Absolute              | SBC $0800      | 6B     | 3    |
| Absolute Indexed (X)  | SBC ($0800), X | 6C     | 3    |
| Absolute Indexed (Y)  | SBC ($0800), Y | 6D     | 3    |
| Indexed Indirect (X)  | SBC ($0800,X)  | 6E     | 3    |
| Indirect Indexed (Y)  | SBC ($0800), Y | 6F     | 3    |

Status flags affected: N, Z, C

## SEC
Set Carry flag.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Implied  | SEC            | 70     | 1    |

Status flags affected: C

## SEI
Set Interrupt Disabled bit.

Addressing modes:

| Mode     | Syntax         | Opcode | Size |
|----------|----------------|--------|------|
| Implied  | SEI            | 71     | 1    |

Status flags affected: I

## STA
Store "A" in memory.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Zero Page             | STA $10        | 72     | 2    |
| Zero Page Indexed (X) | STA ($10), X   | 73     | 2    |
| Absolute              | STA $0800      | 74     | 3    |
| Absolute Indexed (X)  | STA ($0800), X | 75     | 3    |
| Absolute Indexed (Y)  | STA ($0800), Y | 76     | 3    |
| Indexed Indirect (X)  | STA ($0800,X)  | 77     | 3    |
| Indirect Indexed (Y)  | STA ($0800), Y | 78     | 3    |

Status flags affected: (none)

## STX
Store "X" in memory.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Zero Page             | STX $10        | 79     | 2    |
| Zero Page Indexed (Y) | STX ($10), Y   | 7A     | 2    |
| Absolute              | STX $0800      | 7B     | 3    |

Status flags affected: (none)

## STY
Store "Y" in memory.

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Zero Page             | STY $10        | 7C     | 2    |
| Zero Page Indexed (X) | STY ($10), X   | 7D     | 2    |
| Absolute              | STY $0800      | 7E     | 3    |

Status flags affected: (none)

## TAX
Transfer "A" to "X".

Addressing modes:

| Mode                | Syntax     | Opcode | Size |
|---------------------|------------|--------|------|
| Implied             | TAX        | 7F     | 1    |

Status flags affected: N, Z

## TAY
Transfer "A" to "Y".

Addressing modes:

| Mode                | Syntax     | Opcode | Size |
|---------------------|------------|--------|------|
| Implied             | TAY        | 80     | 1    |

Status flags affected: N, Z

## TSX
Transfer stack pointer register to "X".

Addressing modes:

| Mode                | Syntax     | Opcode | Size |
|---------------------|------------|--------|------|
| Implied             | TSX        | 81     | 1    |

Status flags affected: N, Z

## TXA
Transfer "X" to "A".

Addressing modes:

| Mode                | Syntax     | Opcode | Size |
|---------------------|------------|--------|------|
| Implied             | TXA        | 82     | 1    |

Status flags affected: N, Z

## TXS
Transfer "X" to the stack pointer register.

Addressing modes:

| Mode                | Syntax     | Opcode | Size |
|---------------------|------------|--------|------|
| Implied             | TXS        | 83     | 1    |

Status flags affected: (none)

## TYA
Transfer "Y" to "A".

Addressing modes:

| Mode                | Syntax     | Opcode | Size |
|---------------------|------------|--------|------|
| Implied             | TYA        | 84     | 1    |

Status flags affected: N, Z

## XOR
XOR memory value with "A".

Addressing modes:

| Mode                  | Syntax         | Opcode | Size |
|-----------------------|----------------|--------|------|
| Immediate             | XOR #value     | 85     | 3    |
| Zero Page             | XOR $10        | 86     | 2    |
| Zero Page Indexed (X) | XOR ($10), X   | 87     | 2    |
| Absolute              | XOR $0800      | 88     | 3    |
| Absolute Indexed (X)  | XOR ($0800), X | 89     | 3    |
| Absolute Indexed (Y)  | XOR ($0800), Y | 8A     | 3    |
| Indexed Indirect (X)  | XOR ($0800,X)  | 8B     | 3    |
| Indirect Indexed (Y)  | XOR ($0800), Y | 8C     | 3    |

Status flags affected: N, Z
