# Fujifilm X-A1 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-A1** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0003.DAT` (v1.80, 38.41 MB)
- **SHA-256**: `999afd6396cfaed54134a708326ed9a75d319bea2fac85133e66525cde540754`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x61c400` | `0x69cdf8` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x2c025c.bin` | `0x2c025c` | 32-bit | `0xbf19c0` | `0xd98560` | 1 | `decompiled/stream_01_0x2c025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0003.DAT
node open-camera-firmware.mjs unpack FWUP0003.DAT unpacked/
```
