## VRAM Architecture Recap

| Bank | Planes | Size | Present on |
|------|--------|------|------------|
| A | Plane I (Blue), Plane II (Red) | 2 × 8 KB = 16 KB | Base machine |
| B | Plane III (Green), Plane IV (Intensity) | 2 × 8 KB = 16 KB | EXVRAM expansion |

---

## Bank A / Bank B Flip (requires EXVRAM)

Display mode register bit 0 selects Bank A or
Bank B as the source for 320×200 4-color mode:

| DMD value | Mode | Display source |
|-----------|------|----------------|
| `0x00` | 320×200, 4 colors | **Bank A** (Planes I + II) |
| `0x01` | 320×200, 4 colors | **Bank B** (Planes III + IV) |

Therefor

1. Display Bank A (`out (0xCE), #0x00`)
2. Draw into Bank B by writing with WF set to Plane III + IV
3. Wait for VBLANK (`in a,(0xCE)` → check bit 6)
4. Swap: display Bank B (`out (0xCE), #0x01`)
5. Now draw into Bank A (WF → Plane I + II)
6. Repeat

### Page flip is a single OUT instruction

```z80
; === Bank A/B double buffering (4-color mode, EXVRAM required) ===

VRAM_BASE       = 0x8000
PORT_WF         = 0xCC
PORT_RF         = 0xCD
PORT_DMD        = 0xCE

MODE_4COL_BANKA = 0x00     ; DMD 000: 320×200, 4-color, Bank A
MODE_4COL_BANKB = 0x01     ; DMD 001: 320×200, 4-color, Bank B

WF_REPLACE      = 0x80     ; REPLACE write mode

; Plane masks for WF register
PLANE_I         = 0x01
PLANE_II        = 0x02
PLANE_III       = 0x04
PLANE_IV        = 0x08

; Bank A = Planes I+II, Bank B = Planes III+IV
WF_BANKA        = WF_REPLACE | PLANE_I | PLANE_II      ; 0x83
WF_BANKB        = WF_REPLACE | PLANE_III | PLANE_IV     ; 0x8C

current_display: .db 0     ; 0 = showing Bank A, 1 = showing Bank B

; --- Initialize ---
init_double_buffer:
        ; Display Bank A, draw into Bank B
        ld a, #MODE_4COL_BANKA
        out (PORT_DMD), a
        xor a
        ld (current_display), a
        ret

; --- Swap buffers (call during VBLANK) ---
swap_buffers:
        ld a, (current_display)
        xor #1                      ; toggle 0↔1
        ld (current_display), a

        ; Update DMD to show the other bank
        out (PORT_DMD), a           ; 0x00 or 0x01

        ; Update WF to write into the now-hidden bank
        or a
        jr z, .draw_to_b
        ; Showing Bank B → draw to Bank A
        ld a, #WF_BANKA
        out (PORT_WF), a
        ret
.draw_to_b:
        ; Showing Bank A → draw to Bank B
        ld a, #WF_BANKB
        out (PORT_WF), a
        ret

; --- Wait for VBLANK then swap ---
vsync_swap:
.wait_active:
        in a, (PORT_DMD)            ; read video status
        bit 6, a                    ; bit 6 = VBLANK active
        jr nz, .wait_active         ; wait for active display to end
.wait_vblank:
        in a, (PORT_DMD)
        bit 6, a
        jr z, .wait_vblank          ; wait for VBLANK to start
        call swap_buffers
        ret

; --- Draw a byte into the back-buffer ---
; Assumes WF is already set for the hidden bank.
; HL = VRAM address (0x8000..0x9FFF), A = byte value
draw_byte:
        ld (hl), a                  ; WF routes this to the correct planes
        ret
```
