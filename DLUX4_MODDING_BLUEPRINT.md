# Panasonic Lumix DMC-DLUX4 - Reverse Engineering & Modding Blueprint

- **Firmware**: `DLX4_220.bin` (v2.20, 6096384 bytes)
- **MD5**: `ebb02b93192b4a67cfcee8be489def62` (verified)
- **SHA-256**: `3a0e84583c9ec4a5b51e4c8a068bf06aadd7d2dab585a178299a59e8198c001a`
- **SDRAM VMA**: `0x77be0000`
- **Ghidra 12.2 C**: **6,151 functions** (99.95% clean, 274,303 lines, 6.73 MB)

## Partitions (8)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00300000` |
| `03` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00304000` |
| `04` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00308000` |
| `05` | `eep_fixx` | `0x2cb600` | `0x5000` (20 KB) | `0x0030b000` |
| `06` | `osdover` | `0x2d0600` | `0x180000` (1536 KB) | `0x00320000` |
| `07` | `osddata` | `0x450600` | `0x180000` (1536 KB) | `0x004a0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: DLX4 v2.20 ===
Partitions: 8
Program VMA (detected): 0x77be0000
Free Code Cave (0xFF) : 0x280ac0..0x2bffff (253.3 KB)
  .upd          -> 0x22c851:"A:\\DLX4e.upd", 0x22c85d:"A:\\DLX4.upd"
  .AHX          -> 0x239b49:"w\\DLX4.AHX", 0x239b54:"\\DLX4E.AHX"
  FIRMWARE.BIN  -> 0x24fae1:"B:\\FIRMWARE.BIN", 0x24faf1:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x24fac3:"B:\\ROMDATA.BIN", 0x24fad2:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x24f7d7:"B:\\SETUP.ADJ", 0x24f7e5:"A:\\SETUP.ADJ", 0x24faa7:"wB:\\SETUP.ADJ"
  .RAW          -> 0x24f873:".RAW", 0x24f92e:".RAW", 0x24fb9a:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ not found
```
