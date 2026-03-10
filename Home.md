GDG WHID-65040-032 is a Graphics Display Adapter, which contains MZ-700's M60719 display adapter but also a whole other chip with bitplane graphics.
# Bitplane Graphics 
## What a pain for the Z80
The Z80 CPU found in the MZ-800 isn't well suited for handling true bitplane graphics.
Bitplane graphics are better known from the 16 and 32-bit systems of the time like Amiga and Atari ST. Also later Sharp MZ systems like the MZ-1500 and 2500 used bitplanes but with the character graphics which made them more usable compared to how the bitplane graphics are organised in the MZ-800.
## How does it work
![How Bitplanes work](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/bitplanes0.png)

Each bit plane can be written to independently. The contents of the four bit planes are used to generate pixels, with the four bits that control the color of each pixel coming from the four planes. 

![How Bitplanes work](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/Bitplanes.png)
![alt](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/bitplanes2.jpg)
![alt](https://raw.githubusercontent.com/MuffinHop/GDG-WHID-65040-032-Compendium/refs/heads/main/bitplanes3.jpg)

The system supports setting the palette but it has to be set up.

![alt](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/bitplanes5.jpg)
![alt](https://github.com/MuffinHop/GDG-WHID-65040-032-Compendium/blob/main/bitplanes4.jpg)

## Setting up Palette
Since Sharp only displays 4 visible colors chosen from 16 in it's 16kb mode. That mode only needed 4 palette registers. The palette groups allow you to extend this palette in other modes and multiple memory chunks.
The 4-bit pixel value can be treated as two pieces: one part selects group 0-3, the other selects color 0-3 inside that group. Logically that is the same as a 16-entry palette, but physically it is easier to build as 4 banks of 4.
```asm
        ; --- Initialize 16-color palette (IGRB format) ---
        ld hl, #PaletteData
        ld b, #4 ; 4 palette groups
InitPaletteGroup:
        ld a, #0b01000000 ; Select palette group command
        or #4
        sub b
        out (0xF0), a              ; Select group (0-3)
        
        ld c, #4 ; 4 colors per group
InitPaletteColor:
        ld a, (hl)
        inc hl
        out (0xF0), a              ; Write color value
        dec c
        jr nz, InitPaletteColor
        djnz InitPaletteGroup


; ==============================================================================
; DATA & VARIABLES
; ==============================================================================
PaletteData:
        ; Group 0 (colors 0-3): Dark colors
        .db 0b00000000                ; 0: Black
        .db 0b00010001                ; 1: Blue
        .db 0b00100010                ; 2: Red
        .db 0b00110011                ; 3: Magenta
        
        ; Group 1 (colors 4-7): Mild bright colors
        .db 0b00000100                ; 4: Green
        .db 0b00010101                ; 5: Cyan
        .db 0b00100110                ; 6: Yellow
        .db 0b00110111                ; 7: White (grey)
        
        ; Group 2 (colors 8-11): Bright colors with intensity bit set
        .db 0b00001000                ; 8: Bright Black (grey)
        .db 0b00011001                ; 9: Bright Blue
        .db 0b00101010                ; 10: Bright Red
        .db 0b00111011                ; 11: Bright Magenta
        
        ; Group 3 (colors 12-15): Deep Bright colors
        .db 0b00001100                ; 12: Bright Green
        .db 0b00011101                ; 13: Bright Cyan
        .db 0b00101110                ; 14: Bright Yellow
        .db 0b00111111                ; 15: Bright White
```