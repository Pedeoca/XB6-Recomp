<p align="center">
  <img src="logo.jpg" width="220" alt="XB6 RECOMP Logo">
</p>

# XB6 RECOMP

XB6 is a companion project for [Leonida / Mandy](https://github.com/ProjectLeonida/mandy), the open-source Xbox → PC port of GTA 6.
Leonida does the heavy work (loader, Windows shims, RDNA2 → SPIR-V shaders, D3D12 → Vulkan).
XB6 focuses on two things:

- **Older PCs:** getting Leonida to run on hardware it doesn't support out of the box (for example, CPUs without AVX2, using Intel SDE emulation).
- **Easy to use:** a simple launcher and setup, with readable logs.

## Current Status

- **Game:** not playable yet. Nothing loads into the actual game.
- **Furthest point so far:** on the older Leonida base, a white game window stayed open for about 30 seconds before the game stopped on its own (Intel SDE + Vulkan backend).
- **Test setup:** Intel Core i5-3470 (no AVX2, needs Intel SDE) + RX 580 2048SP. Only tested on Intel so far.
- **Next:** testing the new Mandy base.
- **Launcher:** in development.

## Usage

Not available yet. When the launcher is ready, you will only need your own official copy of the game.

## Community

Follow progress, report issues or help out: https://discord.gg/kA6Cc3dwn

## Disclaimer

- XB6 is free and open source (GPL-3.0).
- No game files, keys, or Microsoft/Xbox DLLs are included. You need your own official copy of the game. XB6 does not help you get it or unlock it.
- Intel SDE is made by Intel and is not part of XB6. Download it from Intel's official site.
- XB6 has no affiliation with Rockstar Games or Take-Two. Grand Theft Auto is a trademark of its owners.

## Credits

- [Leonida / Mandy](https://github.com/ProjectLeonida/mandy): the main part of this project (GPL-3.0), continuing NotRexed's original Leonida.
- Intel SDE, by Intel.
