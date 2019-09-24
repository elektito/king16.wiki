# Overview

The KING16 is a little-endian 16-bit computer with ~56K of main memory, 256 8KiB banks of ROM, and 64K of video RAM.

## Memory Layout

| Name                      | Address Range | Size  | Remarks |
|---------------------------|---------------|-------|---------|
| ROM                       | e000-ffff     | 8192  |         |
| Memory-mapped Hardware    | df00-dfff     | 256   |         |
| Start Address             | defe-deff     | 2     |         |
| Interrupt Handler Address | defc-defd     | 2     |         |
| Reserved                  | de00-deff     | 252   |         |
| RAM                       | 0000-ddff     | 56832 |         |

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

| Byte      | Description    |
|-----------|----------------|
| 0 (df00)  | Device ID (1)  |
| 1 (df01)  | Options        |
| 2 (df02)  | Operation      |
| 3 (df03)  | Address (Low)  |
| 4 (df04)  | Address (High) |
| 5 (df05)  | Reserved       |
| 6 (df06)  | Reserved       |
| 7 (df07)  | Reserved       |
| 8 (df08)  | Data 0         |
| 9 (df09)  | Data 1         |
| 10 (df0a) | Data 2         |
| 11 (df0b) | Data 3         |
| 12 (df0c) | Data 4         |
| 13 (df0d) | Data 5         |
| 14 (df0e) | Data 6         |
| 15 (df0f) | Data 7         |

The *Options* byte is used for setting the options of the current operation. At the moment only the least significant bit is used. This bit determines the auto-increment behavior. If set, after a read or write operation, the address is incremented by the size of the read/write operation.

The *address* bytes determine the location of the video RAM that is going to be affected by the operation.

The *operation* byte determines the operation that is requested. Possible values:

| Value | Operation     |
|-------|---------------|
| 0     | No Operation  |
| 1     | Write 1 Byte  |
| 2     | Write 2 Bytes |
| 3     | Write 8 Bytes |
| 4     | Read 1 Byte   |
| 5     | Read 2 Bytes  |
| 6     | Read 8 Bytes  |

The data read during the read operation, or written during the write operation is read from/written to the data bytes (8-15). A one byte operation, only uses data 0, a two byte operation uses data 0-1, and an eight byte operation uses data 0-7.

Notice that the least significant bytes come first. So if writing 8 bytes to video address 0x1000 is requested, data 0 is written to 0x1000, data 1 to 0x1001, data 2 to 0x1002 and so on.

## Video RAM Layout

This is the layout of the video RAM:

| Name                   | Address Range | Size  | Remarks                                   |
|------------------------|---------------|-------|-------------------------------------------|
| Reserved               | f570-ffff     | 2704  |                                           |
| HUD Color Map          | f540-f56f     | 48    | 16 three byte entries                     |
| Sprite Color Map       | f510-f53f     | 48    | 16 three byte entries                     |
| Tile Color Map         | f4e0-f50f     | 48    | 16 three byte entries                     |
| HUD                    | eb80-f4df     | 2400  | 1 screen, 1200 tiles                      |
| Sprites                | e580-eb7f     | 1536  | 256 sprites, 6 byte entries               |
| Tiles                  | c000-e57f     | 9600  | 4 screens, 1200 tile each, 2 byte entries |
| Sprite sheet           | 8000-bfff     | 16384 | 128 sprite images, 128 byte each          |
| Tile sheet             | 0000-7fff     | 32768 | 256 tile images, 128 byte each            |

### Tile sheet
Contains 256 tile images. Each image is 8x8. Each pixel is 4 bits, so each byte contains two pixels. Pixels are stored top to bottom, left to right.

This sheet is used both for the main tiles and the HUD tiles. The HUD tiles are interpreted slightly differently than normal tiles. A value of 0 for the color in particular, is taken to mean transparent. So only 15 actual colors can be used for HUD tiles.

### Sprite sheet
Contains 128 sprite images. Each image is 8x8. Each pixel is 4 bits, so each byte contains two pixels. Pixels are stored top to bottom, left to right. 

Although the colors used in a sprite are 4 bits, only 15 colors can be used. The value 0 for color means a transparent pixel.

### Tiles
There can be four screens worth of tiles. Each tile is 8x8 so on a 320x240 screen we have 1200 sprites. The entries are from top to bottom, left to right. Each entry is two bytes. The first byte is an index to the tile sheet. The second byte contains the options bits as described in the following table:

| Bit #   | Description | 
|---------|-------------|
| 0 (LSB) | Visible     |
| 1       | X Flipped   |
| 2       | Y Flipped   |
| 3       | Reserved    |
| 4       | Reserved    |
| 5       | Reserved    |
| 6       | Reserved    |
| 7 (MSB) | Reserved    |

### Sprites
There can be 256 sprites on screen. Each sprite entry is six bytes:

| Byte # | Description           |
|--------|-----------------------|
| 0      | Index to sprite sheet |
| 1      | X Coordinate (LSB)    |
| 2      | X Coordinate (MSB)    |
| 3      | Y Coordinate (LSB)    |
| 4      | Y Coordinate (MSB)    |
| 5      | Options               |

The x and y coordinates are two byte values, but each is limited by the screen resolution, so x can be from 0 to 319 and y from 0 to 239.

*Options* is a single byte similar to the one used for tiles:

| Bit #   | Description | 
|---------|-------------|
| 0 (LSB) | Visible     |
| 1       | X Flipped   |
| 2       | Y Flipped   |
| 3       | Reserved    |
| 4       | Reserved    |
| 5       | Reserved    |
| 6       | Reserved    |
| 7 (MSB) | Reserved    |

## HUD
The HUD is one screen worth of tiles, that is draw over every thing else on the screen. The tiles are indexed into the tile sheet. However, they are interpreted slightly differently. Similar to the sprites, the value 0 for a color is interpreted as transparent, so only 15 actual colors can be used.

Each entry in this table is two bytes. The first byte is an index to the tile sheet. The second is the options which is interpreted exactly like the options described for tiles.

## Color Maps

Each color map is a 16 entry table. Each entry is three bytes, the first of which is for the color red, the second for green and the third for blue.

For the HUD and sprite color maps, the entry 0 is ignored, since the value 0 in the sprites/HUD tiles is interpreted as transparent.
