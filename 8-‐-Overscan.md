This is still hypothetical. Basically the PAL and NTSC border timings are different **both** vertically and horizontally, we should be able to overscan. 

**If you release a demo before me about this, please greet Ivory Labs proper. :)**
# Theory
Since Sharp MZ-800 only released in PAL regions I will only write this to function in PAL.

## Horizontal
PAL and NTSC almost spend the same amount of time drawing horizontal, so switching to NTSC on a PAL monitor temporarily shouldn't affect the stability of the picture. However, the border region on NTSC is significantly shorter. 
PAL has 288 pixel clocks of border (154+134), NTSC only 112 (58+54). If you switch from PAL to NTSC mid-line while the chip is in the PAL left border phase (154 pixel clocks wide), the NTSC left border is only 58 pixel clocks, the chip could start the active fetch phase earlier than expected, potentially outputting VRAM content into what was supposed to be border area, causing overscan in the left side of the screen.

For right border overscan going from NTSC to PAL should do it. PAL's active fetch window is wider (ends at pixel clock 980) than NTSC's (ends at 836).

If you're running in NTSC and switch to PAL near the end of the active area, the pixel counter is at 800, still inside PAL's active window. The GDG keeps fetching VRAM for ~144 more pixel clocks (29 extra bytes) into what would normally be the right border.

## Vertical
If the GDG wraps the counter rather than resetting, switching from PAL to NTSC at line ~270 could make the chip think it's at line ~8, re-entering VDISP and re-reading VRAM from line 8's address. You'd see a ghost copy of the top of the screen in the bottom border.

NTSC has only ~31 top border lines vs PAL's ~56. 
During PAL's top border (lines ~31–56), switch to NTSC. The counter is past NTSC's top border threshold, therefor the GDG thinks it's in active display and starts drawing VRAM.

## Code
```asm
;;; ===================================================================
;;; MZ-800 OVERSCAN VIA PAL/NTSC TIMING SWITCH (port 0xCF, reg 0x07)
;;; ===================================================================
;;;
;;; Key insight:
;;;   PAL  active area: wider  (left border 154px, right border 134px, 312 lines)
;;;   NTSC active area: narrower (left border 58px, right border 54px, 262 lines)
;;;
;;; To overscan a given edge, switch to the mode whose active area
;;; extends PAST that edge so the GDG keeps fetching VRAM.
;;;
;;; Port 0xCF with B=0x07:  A=0x00 PAL,  A=0x08 NTSC
;;; Port 0xCE read: bit 5 = 0 during HBLANK, 1 during visible
;;;
;;; All examples assume:  DI, VRAM banked in, 320x200x16 mode on port 0xCE

VAL_PAL  = 0x00
VAL_NTSC = 0x08

;;; ===================================================================
;;; 1. RIGHT OVERSCAN
;;; ===================================================================
;;; Run in NTSC. Near end of active area, switch to PAL.
;;; PAL active ends 144 pixel clocks later, then GDG keeps fetching VRAM
;;; into what NTSC considers the right border.

right_overscan:
        ld bc, #0x07CF
        ld a, #VAL_NTSC
        out (c), a              ; start in NTSC mode

        ; sync to HSYNC here

        ld d, #200
.line:
        wait180                 ; NTSC active runs ~158 cy; we're near the end
        ld a, #VAL_PAL
        out (c), a              ; PAL active is wider -> fetch extends right
        wait28                  ; ~28 cy of extra VRAM readout
        ld a, #VAL_NTSC
        out (c), a              ; back to NTSC, line wraps
        dec d
        jp nz, .line

        ld a, #VAL_PAL          ; restore PAL
        out (c), a
        ret


;;; ===================================================================
;;; 2. LEFT OVERSCAN
;;; ===================================================================
;;; Run in PAL. The left border is 154 pixel clocks (vs NTSC's 58).
;;; Switch to NTSC during PAL's left border. NTSC's left border
;;; ended long ago, GDG thinks it's in active area, and starts fetching
;;; VRAM early, spilling content into the left border.

left_overscan:
        ld bc, #0x07CF
        ld a, #VAL_PAL
        out (c), a              ; start in PAL mode

        ; sync to HSYNC here

        ld d, #200
.line:
        ; We're at start of PAL line. Left border = ~30 CPU cycles.
        ; NTSC left border ended ~14 cy ago from line start.
        wait14                  ; inside PAL left border, past NTSC's border end
        ld a, #VAL_NTSC
        out (c), a              ; NTSC thinks we're in active area -> fetch starts!
        wait16                  ; ~16 cy of early VRAM fetch into left border
        ld a, #VAL_PAL
        out (c), a              ; back to PAL before normal active area
        wait158                 ; rest of normal active area + right border
        dec d                   ; 14+7+12+16+7+12+158+4+10 = 240 cy
        jp nz, .line

        ret


;;; ===================================================================
;;; 3. TOP OVERSCAN
;;; ===================================================================
;;; PAL has ~56 top border lines, NTSC only ~31.
;;; During PAL top border lines 31–55, switch to NTSC.
;;; The vertical counter is past NTSC's top border, GDG enters
;;; active display early, fetching VRAM into the top border.

top_overscan:
        ld bc, #0x07CF
        ld a, #VAL_PAL
        out (c), a              ; start in PAL

        ; sync to VSYNC here, then wait ~31 PAL lines
        ; (31 × 227 ≈ 7037 CPU cycles)
        ld e, #31
.wait_top:
        wait213
        dec e                   ; 4
        jp nz, .wait_top        ; 10  227/line

        ; Now at PAL line ~31. NTSC active would have started here.
        ld a, #VAL_NTSC
        out (c), a              ; GDG enters active fetch (top overscan!)

        ; Hold for ~25 lines (25 × 227 ≈ 5675 cy)
        ; Each line, the GDG reads VRAM into the top border area
        ld e, #25
.overscan_top:
        wait213
        dec e
        jp nz, .overscan_top

        ld a, #VAL_PAL
        out (c), a              ; back to PAL before normal active area

        ; Normal 200-line active area follows naturally
        ret


;;; ===================================================================
;;; 4. BOTTOM OVERSCAN
;;; ===================================================================
;;; PAL VBLANK starts at line 200. NTSC also has VDISP=200.
;;; But PAL has 112 blank lines vs NTSC's 62.
;;; After line 199, stay in NTSC -> it tries to VBLANK at line 200
;;; but switch to PAL. PAL's VBLANK timing is more relaxed (112 lines).
;;;
;;; Alternative approach: after the 200 active lines end, switch to
;;; NTSC. If NTSC's vertical counter wraps at 262, but PAL expected
;;; 312, the counter is still counting -> switch back to PAL while
;;; counter is 200-261, PAL thinks it's still in active display
;;; 
;;;
;;; So force the GDG to restart active fetch by
;;; briefly switching modes during early VBLANK.

bottom_overscan:
        ld bc, #0x07CF

        ; (assume we just finished line 199 — active display done)
        ; The GDG has entered VBLANK.

        ; Switch PAL->NTSC->PAL rapidly. If the mode change resets
        ; or re-evaluates the vertical display counter, the GDG
        ; may re-enter active fetch, reading VRAM for extra lines.

        ld a, #VAL_NTSC
        out (c), a              ; switch to NTSC

        ; NTSC also has VDISP=200, so this alone won't help.
        ; But the mode transition may glitch the vertical state machine.
        wait8                   ; brief hold

        ld a, #VAL_PAL
        out (c), a              ; back to PAL
        ; If the GDG re-entered active fetch, we get extra lines.

        ; Hold for ~25 lines to let overscan content display
        ld e, #25
.overscan_bot:
        wait213
        dec e
        jp nz, .overscan_bot

        ret

```
---
The big question mark is whether the GDG horizontal/vertical counters free-run or reset on a mode switch. 