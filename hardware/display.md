# Display

Status: draft, 2026-11, updated 2026-12

The AP30 has a 2.0" IPS panel showing **296×240** pixels, connected by a 22-pin FPC and driven over an **8-bit
i8080 ("MCU") bus** by the RKNanoD's LCD controller (**VOP**). The panel's controller IC is not marked; its vendor
command set (`DF 98 53` unlock, `DE` page select) and its whole init sequence show a **Jadard JD9853**. It is a 240×320
controller used in landscape (320×240), of which columns 24-319 are visible. Pixels are **RGB565**. The bus is
write-only (the VOP has no RD pin, and no TE input is used). The backlight is **PWM0 channel 0 on GPIO2_4 at
15 kHz**; the panel reset is GPIO2_15. This page holds the panel facts, the full init sequence as data, the VOP
interface as the AP30 uses it, and the backlight.

Tags: **[AP30]** firmware V1.7.8 or the device · **[TRM]** RKNanoD TRM V1.0 · **[DS]** a datasheet · **[EM]** Echo
Mini · **[WEB]** public source · **[?]** guess.

![Long white flat-flex connector with pin marks 1 and 22 on the board.](../images/parts/display-fpc-connector.jpg)

*22-pin display FPC connector, side A, display-connector edge (silk 1 and 22). [AP30]*

More photos: [photos.md](photos.md).

## Contents

- [Summary](#summary)
- [Wiring](#wiring)
- [Panel and controller](#panel-and-controller)
- [Geometry: 296×240 on a 240×320 controller](#geometry-296240-on-a-240320-controller)
- [Init sequence (stock)](#init-sequence-stock)
- [Drawing: window, pixel modes, DMA](#drawing-window-pixel-modes-dma)
- [Sleep and wake](#sleep-and-wake)
- [VOP interface and bus timing](#vop-interface-and-bus-timing)
- [Backlight](#backlight)
- [Frame buffer and resources (pointers)](#frame-buffer-and-resources-pointers)
- [Echo Mini differences](#echo-mini-differences)
- [Open questions](#open-questions)
- [Sources](#sources)

## Summary

| Item | Value | Tag |
|---|---|---|
| Panel | 2.0" IPS, 296×240 visible, not touch | [WEB] spec, [AP30] |
| Flex | 22 pins, printed `FDT0201B015-V02`; no controller marking visible | [AP30] |
| Controller | Jadard **JD9853** (vendor unlock `DF 98 53`, page select `DE`) | init sequence [AP30], compared with a maker's demo code for this controller [WEB] |
| Native frame | 240×320 portrait, used rotated (MADCTL 0xA0) as 320×240; visible columns 24..319 | [AP30], native size [?] |
| Pixel format | RGB565 (COLMOD 0x05) | [AP30] |
| Interface | 8-bit i8080 through the VOP (base 0x60070000): D0-D7, WR, RS, CS; write only | [AP30 + TRM] |
| Reset | GPIO2_15, active low | [AP30] |
| TE | enabled in the controller (cmd 0x35) but read by no SoC pin | [AP30] |
| Backlight | PWMB0 channel 0 on GPIO2_4, 15 kHz, 6-entry duty table | [AP30] |
| DMA | DMAC1, hardware request 14 = VOP, 32-bit items to the VOP data register | [AP30] |

## Wiring

| Signal | SoC pin (ball) | Notes |
|---|---|---|
| LCD_D0..D7 | GPIO0_16..23 = GPIO0_C0..C7 (A11, A10, B11, C11, A9, B10, C9, A8), function 1 | muxed in the board pin setup [AP30]; the reference board's wiring [WEB] EVK |
| LCD_CSN | GPIO0_15 = GPIO0_B7 (B8) | chip select |
| LCD_WRN | GPIO0_24 = GPIO0_D0 (B9) | write strobe |
| LCD_RS | GPIO0_25 = GPIO0_D1 (C8) | command (low) / data (high) |
| Panel reset (active low) | **GPIO2_15** = GPIO2_B7 (A4) | GPIO output; also the JTAG0 TCK pin [DS] |
| Backlight | **GPIO2_4** = GPIO2_A4 (A3), PWM0 function | GPIO output low = off [AP30] |
| RD | none known | the VOP has no RDN pin [TRM]; the Echo Mini bit-bangs RD on GPIO0_12 [EM]; on the AP30 GPIO0_12 is driven when entering USB DAC mode, so "RD on GPIO0_12" is unproven [?] |
| TE | none known | the VOP has no TE input [TRM] |
| FPC | 22 pins, connector on side A, left edge (silk `1`, `22`) | 8 data + WR + RS + CS + reset + backlight + supplies + ground fits 22 pins [?]; pinout unknown |

## Panel and controller

- **Controller: Jadard JD9853.** The stock init sequence sends the same bytes in the same order as EastRising's demo code
  for its ER-TFT020A1-4 module, a 2.0" 240×296 IPS panel with this controller: all vendor registers and both gamma
  tables. Only the orientation byte (MADCTL) and the reset pulse differ [AP30 + WEB]. The AP30's panel has another flex (22 pins, 8-bit
  bus; the module has 15 pins and SPI), so the glass and its tuning are probably the same, but not the module [?].
  The pattern of the commands: the vendor "password" `DF 98 53`, page select `DE 00` /
  `DE 01`, vendor registers B2, B7, BB, C0-C4, C8, D0, D7, E6, BE, and standard MIPI-DCS commands for everything else
  [AP30]. The `DF` unlock with JD-style paging is not the ST7789 command set; the Echo Mini's two panels are
  ST7789-type, with E0/E1 gamma and no paging [EM].
- **No colour inversion** command (0x21) is sent [AP30]; the ST7789-type Echo Mini panels need it [EM]. The JD9853
  defaults presumably suit the IPS glass [?].
- **Panel ID:** never read by the stock firmware; reading it needs a bit-banged RD on a GPIO, and the RD pin is not
  known [AP30, ?].
- The stock panel driver is a loadable overlay (overlay 4), chosen by an index in the firmware's configuration
  block [AP30]; see [../firmware/display_and_input.md](../firmware/display_and_input.md).
- **Standard commands the stock firmware does not use, tried on the device** [AP30, device test with a custom image,
  one unit, 2026-11-25]: vertical scroll (`33` / `37`) works but, in this orientation, moves the picture
  **horizontally** and wraps over all 320 controller columns, hidden ones included; idle mode (`39`) reduces the
  picture to 8 colours.

## Geometry: 296×240 on a 240×320 controller

![Controller RAM in the MADCTL 0xA0 orientation, 320 columns by 240 rows, drawn to scale: columns 0 to 23 are not visible, columns 24 to 319 are the visible 296 by 240 glass, logical x = column minus 24, y = row.](../images/diagrams/display-geometry.svg)

- The init sets **MADCTL = 0xA0** (row/column exchange + row-address order flip, RGB order) and **COLMOD = 0x05**
  (16 bpp) [AP30].
- In that orientation the controller addresses 320 columns × 240 rows; the glass shows **columns 24..319** (the
  window routine adds 24 to every column address) and rows 0..239 [AP30].
- **Native geometry:** the panel is natively **240 columns × 320 rows, portrait**. On the AP30's screen the physical
  column addresses run from top to bottom, and physical row 0 is at the right edge [AP30, device test with a custom image, one unit, 2026-11-25].
- **MADCTL works as standard:** MV (bit 5) swaps rows and columns, MY (bit 7) reverses the physical rows (screen
  left/right), MX (bit 6) reverses the physical columns (screen up/down) [AP30, device test with a custom image, one unit, 2026-11-25]. So the stock 0xA0 (MV + MY)
  shows physical rows 0..295, and the 24 hidden lines (columns 0..23 in the stock orientation) are physical rows
  296..319, beyond the left edge. This was seen directly: numbered 8-row stripes written in native order show
  physical row 0 at the right edge and row 295 as the last visible line at the left edge, with nothing of row 296
  visible [AP30, device test with a custom image, one unit, 2026-11-25].
- **The window fills the glass exactly:** a 1-pixel frame drawn at columns 24 and 319 and rows 0 and 239 is fully
  visible, while column 23 (and anything past 319) is hidden [AP30, device test with a custom image, one unit, 2026-11-25].
- **Rounded corners:** the visible area has rounded corners of radius **60 px (±1)**, the same at all four corners.
  The rounding is the panel's own black mask, which cuts through pixels along the arc, so pixels in the corners are
  addressed but not seen [AP30, device test with a custom image, one unit, 2026-11-25].
- **Refresh:** the panel refreshes at **59.95 Hz** (period 16.68 ms ± 0.01). It was measured by tracking the
  repaint front across 29 s of 240 fps video, and one period fits every run. With no TE line on any SoC pin, drawing
  cannot be synchronised to it [AP30, device test with a custom image, one unit, 2026-11-25].
- **Scan direction:** the panel repaints one physical row after another, from the right edge of the screen to the
  left, and crosses the visible width in about 15 ms [AP30, device test with a custom image, one unit, 2026-11-25].
- **Colour depth in practice:** green (64 levels) looks smooth; red and blue (32 levels) show visible steps, and their
  darkest levels are hard to tell from black [AP30, device test with a custom image, one unit, 2026-11-25].
- A portrait mode (240×296) for the picture viewer, the boot logo and a menu animation is done in software by
  rotating coordinates before they reach the frame buffer; the panel stays at MADCTL 0xA0 [AP30].

## Init sequence (stock)

The bus is in byte mode for the whole sequence (VOP write-data bypass on, no split). Each parameter byte is one data
cycle. Delays are the minimums the stock firmware uses [AP30, panel driver in overlay 4]. The vendor values
(steps 2-21) are panel tuning: treat them as opaque data, their meaning needs the controller datasheet.

| # | Command | Parameters (hex) | Delay after | Meaning |
|---|---|---|---|---|
| 0 | (GPIO2_15) | reset high, low, high | 10 ms, 100 ms, 10 ms | hardware reset pulse, 100 ms low |
| 1 | `01` | — | 10 ms | SWRESET |
| 2 | `DF` | `98 53` | | vendor command unlock [?] |
| 3 | `DE` | `00` | | select register page 0 [?] |
| 4 | `B2` | `25` | | vendor (page 0) |
| 5 | `B7` | `00 29 00 51` | | vendor |
| 6 | `BB` | `4F 1A 55 73 63 F0` | | vendor |
| 7 | `C0` | `44 A4` | | vendor (power?) [?] |
| 8 | `C1` | `12` | | vendor |
| 9 | `C3` | `7D 07 14 06 C8 71 6C 77` | | vendor |
| 10 | `C4` | `00 00 94 79 25 0A 16 79 25 0A 16 82` | | vendor |
| 11 | `C8` | `3F 32 2A 22 26 25 1E 1E 1C 1C 19 0E 09 02 06 00`, then the same 16 bytes again (32 bytes) | | gamma (positive / negative identical) [?] |
| 12 | `D0` | `04 06 6B 0F 00` | | vendor |
| 13 | `D7` | `00 30` | | vendor |
| 14 | `E6` | `10` | | vendor |
| 15 | `DE` | `01` | | select page 1 [?] |
| 16 | `B7` | `03 13 EF 35 35` | | vendor (page 1) |
| 17 | `C1` | `14 15 C0` | | vendor (page 1) |
| 18 | `C2` | `06 3A` | | vendor (page 1) |
| 19 | `C4` | `72 12` | | vendor (page 1) |
| 20 | `BE` | `00` | | vendor (page 1) |
| 21 | `DE` | `00` | | back to page 0 |
| 22 | `35` | `00` | | TEON, V-blank only |
| 23 | `36` | `A0` | | MADCTL: landscape (see Geometry) |
| 24 | `3A` | `05` | | COLMOD: 16 bit/pixel RGB565 |
| 25 | `2A` | `00 00 00 EF` | | CASET 0..239 (left over and harmless: every draw sets its own window) |
| 26 | `2B` | `00 00 01 27` | | RASET 0..295 (same) |
| 27 | `11` | — | 120 ms | SLPOUT |
| 28 | `29` | — | 1 ms | DISPON |

After step 28 the driver switches the VOP to two-phase split mode for pixel data [AP30].

**Bring-up order used by the stock firmware** [AP30]: pins to the LCD function, GPIO2_15 output, GPIO2_4 as GPIO
low (backlight off) → release the VOP soft reset (CRU reset id 0x0d) and ungate `hclk_vop` (CRU gate id 0x7f) →
program the bus timing for the current clock → reset pulse + init table → fill and flush a blank frame, draw the
boot logo → only then start the backlight PWM, so GRAM garbage is never visible.

## Drawing: window, pixel modes, DMA

- **Set window:** CASET with (x0 + 24, x1 + 24), RASET with (y0, y1), each as two big-endian 16-bit values, then
  RAMWR (`2C`). Logical coordinates x 0..295, y 0..239 [AP30].
- **Single pixels (CPU):** with two-phase split, one 16-bit write to the VOP data register sends one RGB565 pixel as
  two bus bytes. Used for clears and fills [AP30].
- **DMA blocks:** four-phase split, no half-word swap; each 32-bit word sends two pixels. The stock frame buffer
  stores each pixel pair swapped inside its 32-bit word (the even-x pixel in the upper half), so the VOP sends the
  upper half-word first [AP30, inferred from the pixel writer; confirmed on the device]. With the half-word swap bit
  (`VOP_MCU_CON` bit 4) the lower half-word goes first instead [AP30, device test with a custom image, one unit, 2026-11-25].
- **Byte order:** in two-phase mode the high byte of each 16-bit pixel goes out first [AP30, device test with a custom image, one unit, 2026-11-25].
- **DMA setup** [AP30, decoded with the TRM field names]: DMAC1, memory → peripheral, DMAC flow control; 32-bit
  source and destination; source increments, destination fixed (the VOP data register); bursts of 16 items; source
  on AHB master 2, destination on master 1; destination hardware handshake on **request 14**. One block carries at
  most 0xFF8 (4088) items; longer transfers are chained, up to 18 blocks (~73 000 words). A full 296×240 frame is
  35 520 words, so at least 9 blocks [AP30 + arithmetic]. The same settings drive the panel correctly from a custom
  image (with the linked lists also on master 1); the frame-buffer addresses go to the DMAC as they are, with no
  translation [AP30, device test with a custom image, one unit, 2026-11-25].
- The flush is **synchronous**: the CPU sleeps (WFI) until the DMA-done callback [AP30]. The same DMAC carries the
  I2S audio stream (channel 5) and other users.
- A full frame is 142 080 bytes on the 8-bit bus. **Measured transfer time:** about 19 ms at the boot loader's 48 MHz
  and about 5 ms at 200 MHz with the fastest bus timing. At 48 MHz the LCD bus is the limit, so CPU stores and DMA take
  the same time [AP30, device test with a custom image, one unit, 2026-11-25].
- **Tearing depends on the write order** [AP30, device test with a custom image, one unit, 2026-11-25]:
  * Written in the stock orientation (MADCTL 0xA0, row by row on the screen), a moving vertical line tears into
    slanted pieces. The writes cross the panel's scan, which runs along screen columns (see
    [Geometry](#geometry-296240-on-a-240320-controller)).
  * Written in the panel's native order (MADCTL 0x00 or 0x80), the same line stays straight.
  * Fast horizontal motion still skews across the screen in any order, as on any scanned display.
  * **Timing:** with one full-frame update per panel period (16.68 ms), a frame written in native order, along the
    scan, showed a tear only about 5 % of the time; written against the scan, a fixed split stayed at the right edge.
    At slightly different periods (16.66 and 16.70 ms) the tear drifted across the screen in opposite directions,
    and it stood still at about 16.69 ms, which confirms the 59.95 Hz refresh.

  The VOP has no RD or TE pin, so the LCD bus is write-only from its side [TRM ch. 15]. Whether a GPIO drives the
  panel's RD is open: the Echo Mini uses GPIO0_12, but on the AP30 that pin is driven in USB DAC mode [AP30; EM]
  (open questions 1-3). Until then the scanline read (`45`) is not available and firmware cannot learn the scan phase. Writing in native order at the panel's rate ("near tear-free") is the best firmware can do
  without hardware changes. Fast
  motion also leaves visible ghosting from the LCD's response time [AP30, device observation].

## Sleep and wake

| Action | Sequence [AP30] |
|---|---|
| Standby | DISPOFF (`28`), SLPIN (`10`), 120 ms; then the VOP clock is gated (the panel keeps its picture through SLPIN / SLPOUT; no redraw is needed after wake, device-tested) |
| Wake | clock on, SLPOUT (`11`), 120 ms, DISPON (`29`) |
| Screen off (auto-off or a Power short press) | **backlight only**: PWM stopped, GPIO2_4 low. The panel stays in normal display mode with its last picture; no SLPIN |
| Power-off | goodbye picture with the backlight on (~0.5 s), backlight off, panel standby, then power off |

The stock firmware puts the panel to sleep only for reboot and power-off [AP30]. Sending SLPIN while the screen is
off would probably save panel current [?, unmeasured]. Screen-off key handling:
[../firmware/display_and_input.md](../firmware/display_and_input.md).

## VOP interface and bus timing

The RKNanoD's VOP is an AHB-slave LCD controller with an i8080 output (8-bit, 16-bit option), RGB565 or YUV420
input, half-word and byte swap, up to 400×400, and four data paths (command/data registers, RGB565 FIFO, YUV420
FIFO with line buffer and colour conversion, read path) [TRM ch. 15]. The AP30 uses only the command/data register
path [AP30]. Register-level notes: [soc_peripherals.md](soc_peripherals.md).

Registers the stock driver uses [AP30]:

| Register | Offset | Use on the AP30 |
|---|---|---|
| `VOP_MCU_CON` | 0x00 | written 0x800 (write-data bypass) and 0x002; bits 2:1 (write split phases) switched between 0 (byte mode), 1 (two-phase) and 3 (four-phase) |
| `VOP_MCU_TIMING` | 0x08 | recomputed on every system-PLL change |
| `VOP_MCU_CMD` | 0x28 | one command cycle (RS low) |
| `VOP_MCU_DATA` | 0x2c | data cycles (RS high); DMA target |
| size, FIFO watermark, soft reset, interrupts, status, start | 0x0c-0x24, 0x30 | never used; the CRU reset is used instead of the soft reset |

**Behaviour of the VOP** [AP30, device test with a custom image, one unit, 2026-11-25]:

* The busy bit in `VOP_MCU_STATUS` never reads 1 during CPU writes, so it cannot be used to wait.
* The VOP's FIFO keeps sending after the CPU's last store returns.
* **Writing `VOP_MCU_CON` (changing the mode) or reading any VOP register while words are still queued corrupts the
  transfer.** The stock driver avoids this simply because it never reads the VOP (a search of the whole image finds
  no read of the status or interrupt-status registers [AP30]); the next window starts with a mode write, after the
  synchronous DMA flush.
* **A mode write right after a store is safe** [AP30, device test with a custom image, one unit, 2026-12-21; slowest bus timing]: a RAM-write
  command already on the bus when `VOP_MCU_CON` was written still completed, and one data byte queued behind it was
  sent as well, before the mode change took effect. What the earlier test lost were whole queued bursts; whether a
  queue deeper than one byte can be cut was not measured [?].
* In the split (two- or four-phase) modes a write to the command register sends an extra command cycle, so panel
  commands have to be sent in byte mode (as the stock window routine does).

**Bus timing rule** [AP30]: with n = f_sys / 8 MHz, `csrw` ≈ n/16 (CS-to-strobe lead), `rwpw` ≈ n/12 (strobe
width, clamped 1..63), `rwcs` ≈ n/16 (strobe-to-CS trail, clamped 1..31); e.g. 200 MHz gives 1 / 2 / 1 (register
value 0x1041). The aim is a strobe width roughly constant in nanoseconds across clock levels. When the system runs
from the 24 MHz crystal the register is left at its reset value (all fields act as 1 cycle). `VOP_MCU_TIMING`
counts **hclk** cycles at both 48 and 200 MHz: one step is 20.8 ns at 48 MHz and 5 ns at 200 MHz. A byte costs
roughly the three fields added together plus about 3.5 hclk. Even the fastest setting (1 / 1 / 1) draws correctly:
about 146 ns per byte at 48 MHz and about 33 ns per byte at 200 MHz, so the stock 200 MHz value 0x1041 (1 / 2 / 1)
has margin [AP30, device test with a custom image, one unit, 2026-11-25]. The Echo Mini study reports 0x3083 at 200 MHz,
the RECHO firmware uses 0x1021 [EM]; neither matches the AP30 rule.

The VOP has a second DMA target address (0x60090000 + 0x0c) referenced only by two uncalled routines; probably the
e-ink controller block, unused on the AP30 [AP30, ?].

## Backlight

| Item | Value | Tag |
|---|---|---|
| Output | PWMB0 (base 0x400f0000) channel 0, GPIO2_4 muxed to PWM0 | [AP30] |
| Frequency | 15 kHz: PERIOD = PWM clock / 15 000 | [AP30] |
| Duty | DUTY = percent × PERIOD / 100; CTRL = enabled, continuous mode, duty polarity "negative"; 0 % or 100 % disables the channel instead | [AP30] |
| Level table | six entries **85 / 80 / 70 / 60 / 40 / 95 %**, indexed by a settings-block byte (+0x17) | [AP30] |
| UI | brightness 1-5 in Settings; level 1-5 = table index 0-4, default 4; the sixth entry cannot be chosen | [WEB]; [AP30, code] |
| Polarity | **DUTY is the off time**, as on the Echo Mini: the stock on-times are 15 / 20 / 30 / 40 / 60 / 5 %, so the brightest stock level is only ~60 % on | [AP30, device test with a custom image, one unit]; [EM] |
| Usable range | at the stock 15 kHz setting (nominal; the real PWM clock is not measured) the light works from about 10 % to 100 % on-time and stays dark at 5 % and below, so the stock table's 5 % entry would give a dark screen [provisional] | [AP30, device test, one unit] |
| Off | PWM channel stopped, its clock gated when no other channel runs, GPIO2_4 back to GPIO output low | [AP30] |
| Auto-off timeouts | 15 / 30 / 60 / 180 / 300 / 1800 s or never (settings byte +0x18) | [AP30] |
| Clock / reset ids | pclk_pwm0 gate 0x90, pwm0 reset 0x17 | [AP30 + TRM names] |

Reviewers find the screen hard to read in sunlight [WEB]; the stock levels leave headroom: the brightest uses only
~60 % on-time, and 100 % works [AP30, device test]. The reference board also puts the backlight on PWM0 [WEB] EVK (its user guide draws it on
PWM2, a documentation error).

## Frame buffer and resources (pointers)

How the stock firmware draws (a 296×240 RGB565 frame buffer in RAM split into two pieces, a dirty row band, one
flush per main-loop pass, software effects) is firmware behaviour:
[../firmware/display_and_input.md](../firmware/display_and_input.md). Image, font and string formats (RGB565
big-endian images streamed from flash, 1-bit fonts indexed by Unicode, so no anti-aliasing):
[../formats/resources.md](../formats/resources.md).

## Echo Mini differences

[EM]: 320×170 ST7789-type panel in two variants (ID read with a bit-banged RD), row offset 35, reset timing
50 / 150 / 120 ms, pixels written by the CPU (no DMA) in the stock firmware, backlight PWM at 10 kHz in later work
with DUTY = off time (measured). Same VOP, same PWM block, same GPIO2_15 reset line.

## Open questions

Measurement procedures for the board-level checks ([Test equipment](../testing/README.md)): [panel TE pin](../testing/oscilloscope.md#panel-te-pin).

| # | Question | How it could be answered |
|---|---|---|
| 1 | ~~Exact controller part~~ JD9853 (init sequence equals a maker's code for it); its ID has not been read | read the ID (0x04 / 0xDA-0xDC) with a bit-banged RD once the RD pin is known |
| 2 | 22-pin FPC pinout (RD, TE, backlight, supplies) | continuity with the panel unplugged |
| 3 | Is TE routed to any SoC pin? (Frame rate: 59.95 Hz, measured) | scope the FPC's TE pin (TE is enabled, so pulses should appear) |
| 4 | ~~Which clock `VOP_MCU_TIMING` counts~~ hclk at 48 and 200 MHz (device test); the exact strobe waveform | logic analyser on WRN |
| 5 | ~~Byte and half-word order~~ answered by a device test pattern (see [Drawing](#drawing-window-pixel-modes-dma)) | — |
| 6 | ~~Backlight polarity~~ DUTY = off time (device test); the real PWM clock | scope GPIO2_4 |
| 7 | ~~Window coverage~~ exact (device test), with 60 px rounded corners | — |
| 8 | Role of GPIO2_14: toggling it with the panel running has no visible effect, so it is not the panel reset, enable or backlight [AP30, device test] | continuity to the panel FPC, DAC and amplifier |

## Sources

- [AP30] analysis of firmware V1.7.8: board pin setup, panel driver (overlay 4: init, window, standby, wake, blit),
  pixel writer and frame-buffer routines, PWM backlight driver and its duty table; board inspection (FPC marking,
  connector).
- [TRM] [RKNanoD TRM V1.0](https://rockchip.fr/Rockchip%20RKNanoD%20TRM%20V1.0.pdf) ch. 3 (CRU), 8 (DMAC), 15 (VOP),
  21 (PWM); [DS] [RKNanoD datasheet V1.8](https://rockchip.fr/RKNanoD%20datasheet%20V1.8.pdf) (pins).
- [EM] [iamcheyan/echo-mini-newfw](https://github.com/iamcheyan/echo-mini-newfw) `ETUDE.md` §3.1; RECHO
  ([recho.atzkey.workers.dev](https://recho.atzkey.workers.dev/)).
- [WEB] spec and reviews: [Head-Fi AP30 showcase](https://www.head-fi.org/showcase/hidizs-ap30-music-boy.29215/),
  [../community/user_feedback.md](../community/user_feedback.md); EVK documents in public SDK copies
  ([brian0218/RKNanoD_Wireless_Audio_SDK_V1.5](https://gitlab.com/brian0218/RKNanoD_Wireless_Audio_SDK_V1.5)).
