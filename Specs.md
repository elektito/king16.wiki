# Overview

The KING16 is a little-endian 16-bit computer with ~56K of main memory, 256 8KiB banks of ROM, and 64K of video RAM.

## Memory Layout

| Name                   | Address Range | Size  | Remarks |
|------------------------|---------------|-------|---------|
| ROM                    | e000-ffff     | 8192  |         |
| Memory-mapped Hardware | df00-dfff     | 256   |         |
| Reserved               | de00-deff     | 256   |         |
| RAM                    | 0000-ddff     | 56832 |         |

## Memory-mapped IO

The range df00-dfff (256 bytes) is for memory-mapped IO. There can be 16 peripherals mapped to this area, each with 16 bytes allocated to it. The first byte in each entry, is the identifier of the device, while the rest can be used for specific purposes of each device. The special value of 0 as the identifier, means the entry is not in use.

| Range     | Purpose        |
|-----------|----------------|
| df00-df00 | Device 0 ID    |
| df01-df0f | Device 0 Data  |
| df10-df10 | Device 1 ID    |
| df11-df1f | Device 1 Data  |
| ..        | ..             |
| dff0-dff0 | Device 15 ID   |
| dff1-dfff | Device 15 Data |

### Memory-mapped IO for Video Card

The first entry in the IO area is guaranteed to be the video card. The Device ID for the video card is 1. The following table shows the outline of the IO area for the video card:

| Byte      | Description   |
|-----------|---------------|
| 0 (df00)  | Device ID (1) |
| 1 (df01)  | Options       |
| 2 (df02)  | Operation     |
| 3 (df03)  | Data (low)    |
| 4 (df04)  | Data (high)   |
| 5 (df05)  | Reserved      |
| 6 (df06)  | Reserved      |
| 7 (df07)  | Reserved      |
| 8 (df08)  | Reserved      |
| 9 (df09)  | Reserved      |
| 10 (df0a) | Reserved      |
| 11 (df0b) | Reserved      |
| 12 (df0c) | Reserved      |
| 13 (df0d) | Reserved      |
| 14 (df0e) | Reserved      |
| 15 (df0f) | Reserved      |

## Video RAM Layout

This is the layout of the video RAM:

| Name                   | Address Range | Size  | Remarks |
|------------------------|---------------|-------|---------|
| Reserved               | f570-ffff     | 2704  |         |
| HUD Color Map          | f540-f56f     | 48    |         |
| Sprite Color Map       | f510-f53f     | 48    |         |
| Tile Color Map         | f4e0-f50f     | 48    |         |
| HUD                    | eb80-f4df     | 2400  |         |
| Sprites                | e580-eb7f     | 1536  |         |
| Tiles                  | c000-e57f     | 9600  |         |
| Sprite sheet           | 8000-bfff     | 16384 |         |
| Tile sheet             | 0000-7fff     | 32768 |         |
