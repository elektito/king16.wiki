# Overview

The KING16 is a little-endian 16-bit computer with 64K of main memory and 64K of video RAM.

## Memory Layout

| Name                   | Address Range | Size | Remarks |
|------------------------|---------------|------|---------|
| Special                | ff00-ffff     | 256  |         |
| Memory-mapped Hardware | fe00-feff     | 256  |         |
| Reserved               | fc00-fdff     | 512  |         |
| ROM                    | e000-fbff     | 7168 |         |
| RAM                    | 0000-dfff     |      |         |
|------------------------|---------------|------|---------|
