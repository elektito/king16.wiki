# Overview

The KING16 is a little-endian 16-bit computer with ~56K of main memory, 256 8KiB banks of ROM, and 64K of video RAM.

## Memory Layout

| Name                   | Address Range | Size  | Remarks |
|------------------------|---------------|-------|---------|
| ROM                    | e000-ffff     | 8192  |         |
| Memory-mapped Hardware | df00-dfff     | 256   |         |
| Reserved               | de00-deff     | 256   |         |
| RAM                    | 0000-ddff     | 56832 |         |

## Memory-mapped Hardware

The range df00-dfff (256 bytes) is for memory-mapped peripherals. There can be 16 such peripherals, each with 16 bytes allocated. The first byte, is the identifier of the device, while the rest can be used for specific purposes of each device. The special value of 0 as the identifier, means the entry is not in use.

