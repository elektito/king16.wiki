# Overview

The KING16 CPU has four three 16-bit registers: A, X and Y. "A" is the accumulator while X and Y are used for indexing. There's also a status register which can only be indirectly manipulated or read.

The following addressing modes are supported:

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

