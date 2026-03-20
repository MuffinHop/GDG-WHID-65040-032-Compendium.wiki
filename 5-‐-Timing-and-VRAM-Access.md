# VRAM ACCESS 
## GDG, CPU and VRAM access
The GDG-chip has exclusive access to VRAM, however the GDG has a buffer that replicates direct RAM access. 
The chip operates in two access cycles, 
1) Display cycles, 451 ns 
2) CPU cycles, 451 ns

When the CPU sends a regular read/write data and address signal to the GDG, it will buffer a single 8-bit data request to the specific address in VRAM. The GDG will share every other 451 ns access to VRAM to the CPU via latches and an 8-bit buffer. 

If the CPU requests a read when the GDG needs the VRAM for itself, which is every other 451 ns, the CPU will receive a \WAIT-signal, which will cause the CPU to stop all execution of all instructions, until the GDG will allow the CPU to access the VRAM-buffer again thus dropping the /WAIT-signal and CPU can continue as normal. 

If the CPU sends a write, the GDG will simply buffer it and store it into VRAM after it has finished it's own operations during it's own Display operation cycle, no /WAIT-signal needed since no Z80 instruction will be fast enough to not fill the buffer too quickly, even a Stack Push shouldn't cause an issue due to at normal Z80 operating frequency the buffer will be always ready for new data on time. 451 ns is approximately 1.6 cycles on Z80, and even worst case of 3.2 cycles, the Z80 should not see this affect it's operations.


- **MZ-800 mode**: Uses **cycle-steal** so CPU can access VRAM at any time (display period or blanking), but will be paused with wait states when the GDG needs VRAM for display refresh
- **MZ-700 mode**: CPU write and read only allowed during HBLANK, VBLANK, and two specific write slots during display period

VRAM access for the CPU is handled via bitplane latches. When running in 320x200 16 color mode we spend two CPU write periods to write data due to needing to write to bitplanes 2 and 4.

## CPU wait states and timing

![320x200, with 16 colors timings as an example](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/pictures/16color_display_timings.png)
*One VRAS is 451ns, which is approx 1.6 CPU cycles*

### When the CPU is paused (MZ-800 mode)

In MZ-800 mode, the CPU is paused via `/WAIT` signal insertion in these situations:

1. **VRAM reads during display period**: Wait states are always issued to synchronize CPU read timing with the GDG's alternating VRAM access cycles. The CPU must wait for the GDG to complete its display refresh cycle before reading.

2. **VRAM reads during flyback**: Wait states are issued for synchronization with the GDG timing, though contention is lower during blanking periods.

3. **VRAM writes (indirect)**: Writes use a one-byte buffer in the GDG, so the CPU doesn't wait immediately. However, the actual VRAM write is performed later by the GDG using write latches, typically aligned with the GDG's alternating access slots during display period. 

**Timing**: One VRAM access cycle (VRAS) approx 451ns ≈ **1.6 CPU cycles**, so typical wait is 1-2 CPU cycles per VRAM access conflict.

### Write (1) - Buffered operation
• As there is a one-byte buffer in the GDG, write to the VRAM from the CPU is carried out through the buffer. The CPU writes to the buffer without immediate wait states. But, actual write to the VRAM is done by the GDG with write latches, this usually aligns with GDG flip-flopping VRAM access during display period. 

### Read (2) - Immediate wait
Wait states are issued along with the CPU read action both during displaying and flyback periods to perform reading operation in synchronization with the CPU cycle.

**Mode comparison:**
- **MZ-800 mode**: CPU reads can occur during display period using cycle-steal arbitration; wait states are always issued to synchronize with GDG VRAM access cycles (typically ~1.6 CPU cycles per access)
- **MZ-700 mode**: CPU reads are restricted to HBLANK/VBLANK periods only; read operations requested during display are deferred and pushed to happen during flyback windows

![During Flyback, VRAM Read can cause a /WAIT on the CPU](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/pictures/WAIT_on_Flyback.png)

*In MZ-700 mode, write and read operations are pushed to happen later during flyback periods*

| Signal Name | I/O | Functional description | Note |
| :--- | :--- | :--- | :--- |
| VRAS | O | VRAM Row Address Strobe, control signal | Active low |
| VCAS | O | VRAM Column Address Strobe, control signal | Active low |
| VOE | O | Video Output Enable | Active low |
| VOD0..7 | O | VRAM address signal (multiplexer output) | - |
| VRWR | O | VRAM write signal | Active low |
| VA0..7 | - | VRAM data bus (standard RAM)| |
| VC0..7 | -  | VRAM data bus (optional RAM)| |
| HBLN | - | Horizontal Retrace aka HBLANK | Active low |
| CPU.WR | - | CPU read or write | Active low |
| VRAM.WR | - | Actual VRAM read or write event | Active low |

![320x200](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/pictures/320x200_display_timing.png)
![640x200](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/pictures/640x200_display_timing.png)
![MZ700](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/pictures/MZ700_display_timing.png)

# Video Status: Input 0xCE 
| Bit | Use Case |
| ---: | :--- |
| 0 | Tempo Register from 700 mode|
| 1 | 1=MZ-800 mode 2=MZ-700 mode |
| 2 | Unknown/Nothing? |
| 3 | Unknown/Nothing? |
| 4 | 1=VSync Active 0=VSync Not Active |
| 5 | 1=HSync Active 0=HSync Not Active  |
| 6 | 1=VBlank Active 0=VBlank Not Active  |
| 7 | 1=HBlank Active 0=HBlank Not Active  |



# PAL Video Timing 
In total, there are 312 lines, not interlaced.

**Clock reference**: 
- Pixel clock: **~17.734 MHz**
- Z80 CPU clock: **3.546895 MHz**

## Horizontal timing (per line)

| Phase | Pixel Clocks | CPU Clocks |  Notes |
| :--- | ---: | ---: | :--- |
| H_SYNC pulse | 80 | ~16 | Sync pulse at start of line timing sequence |
| Post-sync interval | 106 | ~21 | Interval before visible border starts |
| Left border | 154 | ~30 | Visible border area |
| Active graphics | 640 | ~128 | Main pixel area |
| Right border | 134 | ~26.8 | Visible border area |
| Pre-next-line interval | 22 | ~4.4 | Interval before next line sync |
| **Total line period** | **1136** |  **227.2** | `80 + 106 + 154 + 640 + 134 + 22` |

Derived visible width (including borders):

- `154 + 640 + 134 = 928` pixel clocks

**CPU cycle conversion** (Z80 @ 3.546895 MHz):
- 1136 pixel clocks ≈ **227 Z80 CPU cycles** per line (~64 µs)
- Ratio: ~5.0 pixel clocks per CPU cycle

## Vertical timing (per frame, PAL)

| Parameter | Lines | Notes |
| :--- | ---: | :--- |
| VDISP | 200 | Active display lines |
| VBLANK | 112 | Vertical blanking lines |
| **VTOTAL** | **312** | Total lines (`0..311`) |


---

# NTSC Video Timing

In total, there are 262 lines, not interlaced.

**Clock reference**: 
- Pixel clock: **~14.318 MHz**

## Horizontal timing (per line)

| Phase | Pixel Clocks | CPU Clocks |  Notes |
| :--- | ---: | ---: | :--- |
| H_SYNC pulse | 64 | ~16 | Sync pulse at start of line timing sequence |
| Pre-sync interval | 74 |  ~18 | Interval before visible border starts |
| Left border | 58 |  ~14 | Visible border area |
| Active graphics | 640 | ~158.5 | Main pixel area (same as PAL) |
| Right border | 54 | ~13 | Visible border area |
| Pre-next-line interval | 22 | ~5.5 | Interval before next line sync |
| **Total line period** | **912** | **226** | `64 + 74 + 58 + 640 + 54 + 22` |

Derived visible width (including borders):

- `58 + 640 + 54 = 752` pixel clocks

**CPU cycle conversion** (Z80 @ 3.546895 MHz):
- 912 pixel clocks ≈ **226 Z80 CPU cycles** per line (~63.7 µs)
- Ratio: ~4.0 pixel clocks per CPU cycle

## Vertical timing (per frame, NTSC)

| Parameter | Lines | Notes |
| :--- | ---: | :--- |
| VDISP | 200 | Active display lines |
| VBLANK | 62 | Vertical blanking lines |
| **VTOTAL** | **262** | Total lines (`0..261`) |

---

## **Sources**

- Sharp MZ-800 Technical Reference Manual
- [Nobomi PAL timings on MZ800](https://www.nobomi.cz/8bit/doc/mz800pal.php)
- [Nobomi NTSC timings on MZ800](https://www.nobomi.cz/8bit/doc/mz800pal.php)
