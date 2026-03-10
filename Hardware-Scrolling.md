# 1) No horizontal scrolling  
THERE IS **NO SMOOTH HORIZONTAL 1-PIXEL PRECISE HARDWARE SCROLLING ON SHARP MZ-800!** Not even byte precise.<br>
Hardware scrolling on the Sharp MZ-800 allows you to only scroll in 8-byte chunks, that is in 64-pixels jumps. <br>
Therefor you **can not use hardware scrolling to achieve horizontal scrolling**. <br>
There seems to be a lot poor documentation on this saying that horizontal scrolling is possible with the scroll registers, put it bluntly horizontal scrolling is not at all possible using the GDG scroll registers this has to be done on the CPU entirely.
***

# 2) Vertical Scrolling
Hardware scrolling is a feature of the GDG that allows you to scroll the display without copying of VRAM data. Instead of copying graphics in VRAM, you simply tell the GDG to start reading from a different Video RAM address. 
 <br>
Instead of moving the data data around, you move your reading window.
 <br>
When GDG reads VRAM data it will change it's addressing based off the scroll registers when it is in the target range.


**Note**: Hardware scrolling is only available in the **MZ-800 graphics modes**, not in the MZ-700 legacy mode. <br>

# 3) How It Works: The Scroll Registers

The MZ-800 has 5 scroll control registers at I/O port `0xCF`:

| Register | Address | Purpose | Size |
| :--- | :--- | :--- | ---: |
| SOF_LO | `0x01CF` | Scroll Offset (low byte) | 8 bits |
| SOF_HI | `0x02CF` | Scroll Offset (high byte) | 2 bits |
| SW | `0x03CF` | Scroll Width | 7 bits |
| SSA | `0x04CF` | Scroll Start Address | 7 bits |
| SEA | `0x05CF` | Scroll End Address  | 7 bits |

# 4) Code Example - How to Scroll the whole image upwards

```asm
Scroll_SOF_LO = 0x01CF ; Scroll Offset (low byte) 8-bits
Scroll_SOF_HI = 0x02CF ; Scroll Offset (high byte) 2-bits 
Scroll_SW = 0x03CF ; Scroll Width (0-127) 7-bits ... ( value & 0x7f ) << 6
Scroll_SSA = 0x04CF ; Scroll Start Address 7-bits ... ( value & 0x7f ) << 6
Scroll_SEA = 0x05CF ; Scroll End Address 7-bits ... ( value & 0x7f ) << 6
        ld hl, (Shift_Y)
        ; add 5
        ld bc, #5 * 3
        add hl, bc
        ld (Shift_Y), hl

        ; Update scroll offset (SOF is valid in 0..999 units)
        ld hl, (Shift_Y)
        ld de, #1000
.sof_mod_1000:
        or a
        sbc hl, de
        jr nc, .sof_mod_1000
        add hl, de

        ld a, l
        ld bc, #Scroll_SOF_LO
        out (c), a
        ld a, h
        and #0x03
        ld bc, #Scroll_SOF_HI
        out (c), a

        ; SW = SEA - SSA
        ld bc, #Scroll_SW
        ld a, #0x7D
        out (c), a

        ; SSA
        ld bc, #Scroll_SSA
        ld a, #0
        out (c), a

        ; SEA
        ld bc, #Scroll_SEA
        ld a, #0x7D
        out (c), a
```

********
## References
- MZ-800 Technical Reference Manual - Hardware Scroll section
