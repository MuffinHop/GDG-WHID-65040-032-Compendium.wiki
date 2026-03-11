# 1. VRAM Banks (I–IV)

The MZ-800 has four physical 8KB VRAM banks:

| Bank | Label | Type |
|---|---|---|
| VRAM_I | Plane 1 (Blue) | Internal |
| VRAM_II | Plane 2 (Red) | Internal |
| VRAM_III | Plane 3 (Green) | External (EXVRAM) |
| VRAM_IV | Plane 4 (Intensity) | External (EXVRAM) |

Only banks I and II are built into the base machine. Banks III and IV require the optional expansion VRAM daughterboard. If EXVRAM is absent, reads from those banks return `0xFF`.

---

# 2. Screen Modes - Output Port 0xCE

| Mode | Resolution | Colors | Banks Active | Notes |
|---|---|---|---|---|
| `320×200 @ 4/A` | 320×200 | 4 | VRAM_I, VRAM_II | Bank A only |
| `320×200 @ 4/B` | 320×200 | 4 | VRAM_III, VRAM_IV | Bank B only (EXVRAM) |
| `320×200 @ 16` | 320×200 | 16 | VRAM_I–IV | **HICOLOR mode** |
| `640×200 @ 2/A` | 640×200 | 2 | VRAM_I, VRAM_II | Even byte -> I, odd -> II |
| `640×200 @ 2/B` | 640×200 | 2 | VRAM_III, VRAM_IV | Even byte -> III, odd -> IV |
| `640×200 @ 4` | 640×200 | 4 | VRAM_I–IV | Planes I and III only per pixel |


| DMD bits 2:0 | Mode name | Resolution | Colors | VRAM planes used | Palette behavior | EXVRAM needed | Notes |
|---|---|---|---|---|---|---|---|
| 000 | 320x200 @ 4/A | 320x200 | 4 | Plane I + Plane II | 2-bit pixel index maps through PAL0..PAL3 | No | Bank A (internal VRAM) |
| 001 | 320x200 @ 4/B | 320x200 | 4 | Plane III + Plane IV | 2-bit pixel index maps through PAL0..PAL3 | Yes | Bank B (external VRAM) |
| 010 | 320x200 @ 16 | 320x200 | 16 | Plane I + II + III + IV | 4-bit index; PALGRP selects one 4-color group remapped by PAL0..PAL3 | Yes for full mode | Main hi-color mode |
| 011 | 320x200 @ 16 (undocumented) | 320x200 | 16 (quirky) | I/II/III/IV with special mix rules | PALGRP-decode | Yes | Explained below |
| 100 | 640x200 @ 2/A | 640x200 | 2 | Plane I (even bytes) + Plane II (odd bytes) | 1-bit pixel maps through PAL0 or PAL1 | No | Interleaved even/odd byte fetch |
| 101 | 640x200 @ 2/B | 640x200 | 2 | Plane III (even) + Plane IV (odd) | 1-bit pixel maps through PAL0 or PAL1 | Yes | Bank B version of 2-color mode |
| 110 | 640x200 @ 4 | 640x200 | 4 | Even: I+III, Odd: II+IV | 2-bit pixel maps through PAL0..PAL3 | Yes | 4-color wide mode with interleaving |
| 111 | 640x200 @ 4 (undocumented) | 640x200 | 4 (quirky) | III or IV only, depending on odd/even | PALGRP-decode | Yes | Explained below |

### Mode 011 
1. A pixel normally has 4 bits in 320x200 16-color mode.
2. Top 2 bits pick a group (which block of 4 colors).
3. Bottom 2 bits pick one of the 4 colors inside that group.

In normal mode 010:
- All 16 color indexes are possible, as expected.

In mode 011:
- One chosen group (PALGRP) is treated specially.
- For that group only, the machine ignores the bottom 2 bits and forces them to a fixed value.
- Result: all 4 colors in that group collapse into one color output.
- Other groups still behave normally.

### Mode 111
one source bit is duplicated into both color bits:
source bit 0 becomes color code 00
source bit 1 becomes color code 11
That means, in practice, only two palette codes appear: 0 and 3.
So even though the mode is listed as 640x200 at 4, it behaves like a 2-color output path most of the time (using PAL0 and PAL3).

Interestingly however the official modes (100, 101, 110) use symmetrical, clean VRAM fetch paths. However Mode 111 doesn't and is interleaved with Banks A and B. Hmm... there's potential here stay tuned. :)

## Display Register explanation
| Bit | Meaning |
|---|---|
| 3 | 0 = MZ-800 mode family |
| 2 | 0 = 320 wide, 1 = 640 wide |
| 1 | 0 = low-color path, 1 = hi-color path |
| 0 | A/B bank selector |

---

# 3. WF Register (Port 0xCC) - Write Latch
This might be most useful feature of the hardware.
It is possible apply logical operations to your writes and write to multiple planes at the same time.

**Bit layout:**

| 7  6  5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|
|Write Mode|VRAM Bank Select|Plane 3|Plane 2|Plane 1|Plane 0|

- **[4]** - VRAM bank select (0 = bank A, 1 = bank B). Only meaningful in non-HICOLOR REPLACE/PSET modes.
- **[3:0]** - Plane select bitmask (which plane or planes receive the write)

**Write mode encoding:**

| Bits [7:5] in port byte | Internal mode | Operation |
|---|---|---|
| `000`  | SINGLE | `vram = value` (direct write to selected planes only) |
| `001`  | EXOR | `vram = value XOR vram` |
| `010`  | OR | `vram = value OR vram` |
| `011`  | RESET/AND | `vram = ~value AND vram` (clears bits in vram where value=1) |
| `10x`  | REPLACE | Selected planes: `vram = value`; unselected planes: `vram = 0x00` |
| `11x`  | PSET | Selected planes: `vram = value OR vram`; unselected planes: `vram = ~value AND vram`, therefor only setting a specific color where needed |

---

## REPLACE Mode and PSET Mode

**REPLACE**  absolute write:
- Selected planes -> write `value`
- All other available planes -> write `0x00`

When you need to replace what was on this drawing area previously and replace it with the write value.

**PSET** -conditional accumulate:
- Selected planes -> `value OR vram` (accumulate, never clear set bits)
- Non-selected planes -> `~value AND vram` (erase only the bits where value has data)

Best for: Best for setting a specific color at the pixels you're writing to, leaves the previous pixels.

---

# 4. RF Register (Port 0xCD) - Read Filter

Mirrors the WF structure for reads:

```
 7   6   5   4   3   2   1   0
[SR][NC][NC][VB][IV][III][II][I ]
```

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SINGLE/SEARCH | Not Used | Not Used | Bank select | Plane 3 | Plane 2 | Plane 1 | Plane 0 |

|Write Mode|VRAM Bank Select|Plane 3|Plane 2|Plane 1|Plane 0|
- **[7]** - `0` = SINGLE read, `1` = SEARCH mode
- **[3:0]** - Which planes to read from

**SINGLE read:** Reads the selected plane AND-fold. If you select multiple planes, the result is `plane1 & plane2 & ...`. This lets you test whether a bit is set in all selected planes simultaneously. Reading with no planes selected returns `0xFF`. Reading EXVRAM when absent returns `0xFF` there for we need the Bank select.

**SEARCH mode:** Hardware-accelerated color matching. With SEARCH=1, a read returns a byte where each **bit** = 1 if the pixel at that column position matches the color pattern defined by the selected planes. The logic:

```
result_bit = (AND of selected planes' bits) AND NOT (OR of non-selected planes' bits)
```

In other words: bit N is 1 only when planes in `regRF_PLANE` are all 1 at bit N, and all other available planes are all 0 at bit N - i.e., the pixel exactly matches the indexed color. This lets you scan an entire 8-pixel row for pixels of a specific color in a single `in` instruction, no software bit extraction loop needed.

---

# 5. 640×200 Mode - Even/Odd Byte Interleaving

In 640-pixel-wide modes, the hardware maps a logical VRAM address to two physical bytes by halving the address:

```
logical_addr -> phy_addr = logical_addr >> 1
even logical byte -> stored in VRAM_I (or VRAM_III)
odd logical byte  -> stored in VRAM_II (or VRAM_IV)
```
