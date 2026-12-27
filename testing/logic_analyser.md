# Logic analyser

Status: draft, 2026-11, updated 2026-12

A logic analyser records several digital lines at once, as ones and zeros over time, and software decodes them into
bus traffic: bytes on a UART, register writes on I2C, audio samples on I2S. The cheapest kind (8 channels, 24 MHz,
a few euros) with the free sigrok / PulseView software covers what the AP30 needs:

- **Who programs the DAC in USB DAC mode**: the AP30 firmware, or the Realtek USB-audio chip.
- **Decoding the DAC's I2C and I2S** in the stock firmware.
- **Both directions of the Bluetooth UART** at once.

Unlike an oscilloscope it shows only high or low, not the analogue shape. That is all a bus decode needs.

Tags: as in [README.md](README.md).

## Contents

- [What it answers for the AP30](#what-it-answers-for-the-ap30)
- [Choosing an analyser](#choosing-an-analyser)
- [Sample rate rules](#sample-rate-rules)
- [Software setup](#software-setup)
- [Connecting to the board](#connecting-to-the-board)
- [DAC traffic in USB DAC mode](#dac-traffic-in-usb-dac-mode)
- [Decoding I2C, I2S and UART](#decoding-i2c-i2s-and-uart)
- [Common mistakes](#common-mistakes)
- [Safety](#safety)
- [Sources](#sources)

## What it answers for the AP30

| Question | Lines | Status |
|---|---|---|
| [Who sets up the CS43198 in USB DAC mode](#dac-traffic-in-usb-dac-mode) | DAC I2C: SCL, SDA | open |
| What the stock firmware writes to the DAC and when (cross-check of the init sequence) | DAC I2C | the sequence is known from the firmware [AP30]; a capture confirms timing |
| The I2S format on the wire (word length, frame, rates) | I2S1: SCLK, LRCK, SDO | known from the firmware [AP30]; capture confirms |
| SoC ↔ Bluetooth chip, both directions | UART1 TX and RX | open |

Facts: [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md), [usb.md](../hardware/usb.md),
[bluetooth.md](../hardware/bluetooth.md).

## Choosing an analyser

| Band | What you get | Notes |
|---|---|---|
| very low | **8 channels, 24 MHz**, USB, based on the Cypress FX2 chip; supported by sigrok's open `fx2lafw` firmware | enough for I2C, UART and I2S at 44.1 / 48 kHz |
| low | 16 channels, 100-500 MHz, deeper buffer, adjustable input threshold (makers such as DreamSourceLab, Kingst) | I2S at 192 kHz, the panel bus |
| medium to high | branded analysers with polished software and analogue channels (Saleae and similar) | comfort, not needed for these checks |

The cheap FX2 units come without a usable input-protection stage and with a fixed threshold around 1.4 V. That suits
3.3 V logic. Many are sold as clones of a branded product; with sigrok you don't need the branded software. Buy one
with a set of **grabber clips** (small hook clips), or get the clips separately ([hand_tools.md](hand_tools.md#probe-tips)).

## Sample rate rules

Sample at least **4× the fastest signal**, better 10×:

| Signal on the AP30 | Fastest edge rate | Minimum sample rate | 24 MHz unit? |
|---|---|---|---|
| UART1 at 115200 baud | 115 kHz | 1 MHz | yes |
| DAC I2C at 400 kHz | 400 kHz | 2-4 MHz | yes |
| I2S at 44.1 / 48 kHz (SCLK = 64 × fs) | 2.8 / 3.1 MHz | 12-16 MHz | yes, at 24 MHz |
| I2S at 96 kHz | 6.1 MHz | 24 MHz | at its limit; use 2-3 channels only |
| I2S at 192 kHz | 12.3 MHz | 50 MHz or more | no |

The cheap units stream over USB 2.0: at 24 MHz they keep up only with a few channels. If PulseView reports lost
samples, enable fewer channels or lower the rate.

I2S formats: SCLK = 64 × sample rate, 32-bit slots, 24-bit data, I2S framing [AP30,
[audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md)].

## Software setup

1. Install **PulseView** (the sigrok GUI) from [sigrok.org](https://sigrok.org/wiki/Downloads) or your package
   manager.
2. Linux: install sigrok's udev rules (the package usually does) so the device opens without root. Windows: use
   **Zadig** to give the analyser the WinUSB driver, as the sigrok wiki describes.
3. Plug in the analyser. In PulseView choose the driver **fx2lafw** (for FX2 units) and scan; the device appears.
4. Set the sample rate and the number of samples (for example 24 MHz × 100 M samples = about 4 s).
5. Test it on something known first, for example the USB-serial adapter's TX pin while typing in a terminal, decoded
   as UART.

## Connecting to the board

- **Ground first:** one analyser GND lead to a `G` pad or the USB-C shell. Use two ground leads if the analyser has
  them; long ground leads make fast edges messy.
- **Signals:** hook clips on component leads, or thin tack wires soldered to vias or component pads, ending in a
  header the analyser clips onto ([hand_tools.md](hand_tools.md#tack-wires)). The SoC's balls are under the chip:
  use vias or the far-end component pins.
- **The DAC's control lines** run from the SoC (GPIO2_13 SCL, GPIO2_12 SDA, I2C1 pin set C) to the CS43198 (QFN-40,
  centre of side A) [AP30]. Its pin pitch is 0.4-0.5 mm: don't clip onto the QFN's pins; find the pull-up resistors
  or vias on those traces.
- The `SCL` / `SDA` / `VDD` test pads below the encoder are **an I2C bus of unknown purpose**, not necessarily the
  DAC's [?] ([board_ap30.md](../hardware/board_ap30.md#test-pads)). Check with the meter (player off) whether they
  connect to the DAC's lines before relying on them.
- Inputs are high-impedance: the analyser listens without disturbing the bus, as long as no clip shorts two pins.

## DAC traffic in USB DAC mode

**Question:** in USB DAC mode the Realtek USB-audio chip takes over the audio path [AP30,
[usb.md](../hardware/usb.md)]. Who configures the CS43198 then: the AP30 firmware before handing over, or the
Realtek chip over its own I2C connection?

1. Player off. Attach GND, SCL and SDA leads (vias on the DAC's control lines).
2. In PulseView: channels for SCL and SDA, 4 MHz, a capture of 20-30 s. Add the **I2C** decoder and assign the
   channels.
3. Start capture. Power on and start a track (the stock firmware's DAC setup should appear: writes to address
   0x33). Save this as a reference.
4. New capture: from the main menu enter **USB DAC mode** with the computer connected, then play audio from the
   computer, change the volume and the sample rate on the computer side.
5. Look at who talks:
   - Writes to 0x33 at the moment of entering DAC mode only → the AP30 firmware configures the DAC and the Realtek
     chip only streams audio.
   - Writes that follow volume or sample-rate changes on the computer → something else on the bus (the Realtek chip)
     drives the DAC; check whether the timing matches the SoC's side being idle.
   - No traffic at all → the DAC may be held in a fixed state, or the Realtek chip reaches it on another path.

Add I2S channels (SCLK, LRCK, data) on a second run to see which clock domain feeds the DAC in that mode.

## Decoding I2C, I2S and UART

| Decoder | Channels | Settings |
|---|---|---|
| I2C | SCL, SDA | 7-bit address; the CS43198 is 0x33 (8-bit 0x66); each write is 3 address bytes, a control byte, then data [AP30 + DS] |
| I2S | SCLK, LRCK (WS), SD | 32-bit slots, MSB first, one-bit delay (standard I2S); read the sample values to check the word length |
| UART | one line per direction | 115200 baud, 8N1; show the data as hex |

Export a decoded table (PulseView: right-click the decoder row → export annotations) to keep the result as text.

## Common mistakes

- **No ground lead**, or a ground on the wrong board: random data.
- **Too low a sample rate**: decoders report errors or show nonsense. Apply the 4× rule.
- **Too many channels at a high rate** on a USB 2.0 unit: lost samples.
- **A clip slipping onto two QFN pins**: work on vias and resistor pads, not on chip pins.
- **A 5 V signal on an unprotected input:** the AP30 has no 5 V logic, but the cheap units have no protection.

## Safety

- The analyser only listens, but every lead is a chance for a short. Attach leads with the player off, check with
  the meter that no two leads touch, then power on.
- Don't connect the analyser's ground anywhere other than a ground point.

## Sources

- Bus facts: [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md), [usb.md](../hardware/usb.md),
  [board_ap30.md](../hardware/board_ap30.md).
- [sigrok wiki](https://sigrok.org/wiki/Main_Page), [fx2lafw](https://sigrok.org/wiki/Fx2lafw),
  [PulseView](https://sigrok.org/wiki/PulseView).
