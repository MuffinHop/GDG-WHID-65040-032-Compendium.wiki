[On MZ-700 legacy mode bank switches](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/wiki/MZ%E2%80%90700-Legacy-Mode#memory-bank-switching---mz-700-mode)


# **Memory Bank Switching - MZ-800 Mode**

## **Output Port Bank Switches**

| Output Port | Function |
| :--- | :--- |
| **0xE0** | `0x0000`-`0x7FFF` DRAM |
| **0xE1** | `0xE000`-`0xFFFF` DRAM |
| **0xE2** | `0x0000`-`0x0FFF` to Monitor ROM |
| **0xE3** | `0xE000`-`0xDFFF` to Monitor ROM |
| **0xE4** | `0x0000`-`0x1FFF` to Monitor ROM<br>`0x1000`-`0x1FFF` CGROM<br>`0x2000`-`0x7FFF` DRAM<br>`0x8000`-`0xBFFF` to VRAM(NOTE)<br>`0xE000`-`0xFFFF` to Monitor ROM |
| **0xE5** | EXROM on at `0xD000 - 0x7FFF` |
| **0xE6** | EXROM off at `0xD000 - 0x7FFF` |

(NOTE) In case of 320x200 mode, contents of 0x8000 to 0x9FFF are transferred instead, and those after 0xA000 are DRAM.
0xE4 state is what after Hard RESET the computer will default to. <br>
## **Input Port Bank Switches**

| Input Port | Function |
| :--- | :--- |
| **0xE0** | VRAM at 0x8000 to 0xCFFF (NOTE) |
| **0xE1** | VRAM off, back to DRAM |

(NOTE) In case of 320x200 mode, contents of 0x8000 to 0x9FFF are transferred instead, and those after 0xA000 are DRAM.