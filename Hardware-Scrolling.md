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
1. Write to 5 registers
2. When GDG reads VRAM data it will change it's addressing based off the scroll registers when it is in the target range.
3. Done!


**Note**: Hardware scrolling is only available in the **MZ-800 graphics modes**, not in the MZ-70 legacy mode. <br>

# 3) How It Works: The Scroll Registers

The MZ-800 has 5 scroll control registers at I/O port `0xCF`:

| Register | Address | Purpose | Size |
| :--- | :--- | :--- | ---: |
| SOF_LO | `0x01CF` | Scroll Offset (low byte) | 8 bits |
| SOF_HI | `0x02CF` | Scroll Offset (high byte) | 2 bits |
| SW | `0x03CF` | Scroll Width | 8 bits |
| SSA | `0x04CF` | Scroll Start Address | 7 bits |
| SEA | `0x05CF` | Scroll End Address  | 7 bits |


********
## References
- MZ-800 Technical Reference Manual - Hardware Scroll section
