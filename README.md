# ⚡ XB6 RECOMP

> Native Windows compatibility layer for GTA 6 (Xbox) using Windows Shims, built to run the game on low-end PCs that wouldn't normally be able to boot it.

---

## 🚀 Current Progress

- ✅ **Game Window:** Boots on Windows
- ✅ **Xbox DLLs:** 99% translated to Windows Shims
- 🚧 **Graphics (3D to Vulkan):** In progress (1% remaining)
- 💻 **Hardware Support:** Currently works on low-end PCs (**Intel CPUs only** at the moment)
- 🎨 **User Interface:** Actively being improved for an easy, plug-and-play experience

---

## 🛠️ How It Works (Goal)

Unlike heavy emulators, **XB6 RECOMP** takes advantage of the shared `x86-64` architecture between Xbox and Windows, translating Xbox DLL calls directly into native Windows Shims to maximize FPS on weaker hardware.

Once ready, launching will be simple:
```bash
xb6-recomp.exe --run
