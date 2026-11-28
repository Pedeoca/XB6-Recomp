# XB6 RECOMP

A Windows compatibility layer for GTA 6 (Xbox) using Windows Shims. The main goal here is to make the game boot and run natively on low-end PCs that normally wouldn't handle it, taking advantage of the shared x86-64 architecture between Xbox and Windows instead of relying on heavy emulation.

## Current Status

- **Xbox DLLs:** 100% translated into Windows Shims.
- **Booting:** The app already opens a window and runs the first few seconds (doesn't load into the actual game yet).
- **Test Setup:** Tested and working so far on an **Intel Core i5-3470** with an **RX 580** (Intel CPUs only for now).
- **UI:** Currently reworking the interface to keep it simple and straightforward — no endless text guides or manual file pasting needed.

## Usage (Goal)

Once everything is wired up, launching should just be a matter of having your official game files and running:

```bash
xb6-recomp.exe --run
