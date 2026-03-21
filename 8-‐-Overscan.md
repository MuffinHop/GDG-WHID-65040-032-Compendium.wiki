This is still hypothetical. Basically the PAL and NTSC border timings are different **both** vertically and horizontally, we should be able to overscan. 

# Theory
Since Sharp MZ-800 only released in PAL regions I will only write this to function in PAL.
## Horizontal
PAL and NTSC almost spend the same amount of time drawing horizontal, so switching to NTSC on a PAL monitor temporarily shouldn't affect the stability of the picture. However, the border region on NTSC is significantly shorter. 
PAL has 288 pixel clocks of border (154+134), NTSC only 112 (58+54). If you switch from PAL to NTSC mid-line while the chip is in the PAL left border phase (154 pixel clocks wide), the NTSC left border is only 58 pixel clocks, the chip could start the active fetch phase earlier than expected, potentially outputting VRAM content into what was supposed to be border area, causing overscan in the left side of the screen.
## Vertical
If the GDG wraps the counter rather than resetting, switching from PAL to NTSC at line ~270 could make the chip think it's at line ~8, re-entering VDISP and re-reading VRAM from line 8's address. You'd see a ghost copy of the top of the screen in the bottom border.

---
The big question mark is whether the GDG horizontal/vertical counters free-run or reset on a mode switch. 