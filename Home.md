# The GDG WHID 65040-032

The GDG is Sharp's custom gate array for the MZ-800 (1984). 

The GDG chip handles everything: bitmap display, MZ-700 graphics backward compatibility, memory banking, VRAM bus arbitration, palette, scrolling and video generation in general.

## Bitplane Graphics

Like the Amiga and Atari ST, the MZ-800 uses planar bitplanes, each pixel's color is assembled from corresponding bits across separate memory planes. 

But there is no blitter, no copper, no sprites, no smooth horizontal scroll (hardware only scrolls vertically in 8-byte jumps), 16-color palette and Z80's a poor match for bitplane work! 