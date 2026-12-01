# Panasonic Lumix DMC-DLUX4 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (6,151 functions / 274,303 lines of C)** for the **Panasonic Lumix DMC-DLUX4** (v2.20, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (UPD `encMode=1`)**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip.
  - MD5: `ebb02b93192b4a67cfcee8be489def62`.
  - SHA-256: `3a0e84583c9ec4a5b51e4c8a068bf06aadd7d2dab585a178299a59e8198c001a`.
- **Full C Decompilation Included (`decompiled/dlux4_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77be0000`** (`mn10300:LE:32:default`).
  - **6,151 functions** decompiled (**99.95% clean**, **274,303 lines of C**, ~6.73 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/dlux4_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `DLX4_220.bin` | Official v2.20 firmware image |
| `DLUX4_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin dlux4_program.elf auto
```
