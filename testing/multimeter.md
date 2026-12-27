# Multimeter

Status: draft, 2026-11, updated 2026-12

A digital multimeter answers more of the AP30's open hardware questions than any other instrument, and a basic one
is enough. On this board it does three jobs:

- **Continuity**, with the player off: which pad or pin connects to which.
- **DC volts**, with the player on: which lines are high or low in each stock mode.
- **AC volts**, playing a test tone into a dummy load: the output level.

This page covers what to look for in a meter, how to use each mode safely on a small board, and the step-by-step
procedure for each AP30 check that needs one. The general probing rules are in
[README.md § Probing rules](README.md#probing-rules-for-the-ap30-board).

Tags: as in [README.md](README.md). General advice carries no tag.

## Contents

- [What it answers for the AP30](#what-it-answers-for-the-ap30)
- [Choosing a meter](#choosing-a-meter)
- [Using the three modes](#using-the-three-modes)
- [AP30 procedures](#ap30-procedures)
- [Common mistakes](#common-mistakes)
- [Safety](#safety)
- [Sources](#sources)

## What it answers for the AP30

| Check | Mode | Player | Status |
|---|---|---|---|
| [Jack detect switches](#jack-detect-switches) | continuity | off | open: 3.5 mm detect = GPIO0_13 [measured]; how the 4.4 mm jack is detected is unknown |
| [Wheel press](#wheel-press) | continuity, then DC V | off, then on | **answered**: the wheel press is the PLAYON power-key input [measured] ([input.md](../hardware/input.md)) |
| [`TX` pad to the Bluetooth chip](#tx-pad-to-the-bluetooth-chip) | continuity | off | open |
| [MCLK to the DAC](#mclk-to-the-dac) | continuity | off | open |
| [GPIO levels in stock modes](#gpio-levels-in-stock-modes) | DC V | on | mostly answered: GPIO1_4 = amp enable, GPIO2_1 = mute, GPIO0_12 = source switch, GPIO2_2 = DAC power [measured]; GPIO2_14 and the parts each line acts on are open |
| [RTC wiring](#rtc-wiring) | continuity | off | open |
| [Output level (AC volts)](#output-level-ac-volts) | AC V | on, playing | open |
| Panel flex pinout | continuity | off, flex unplugged | open; see [oscilloscope.md](oscilloscope.md#panel-te-pin) |

## Choosing a meter

Any meter with these is enough for the AP30:

| Feature | Why |
|---|---|
| Continuity with a **fast beeper** | you look at the probe tips, not the display; a slow beeper misses short contacts |
| Auto-ranging DC V, 2 decimal places at 3 V or better | logic levels on the board are 0 V and about 3.3 V |
| AC V with a stated **frequency range** | audio tests need a known range (see [AC volts](#ac-volts)) |
| **True RMS** (nice to have) | correct AC readings for non-sine signals; for the sine test tones used here it doesn't matter |
| Diode test | tells a real connection from a path through a chip's protection diode |
| Thin, sharp probes, or a meter that takes standard 4 mm / 2 mm probe tips | the board's pads are 0.5-1 mm; see [hand_tools.md](hand_tools.md#probe-tips) |

| Band | What you get | Examples of the category |
|---|---|---|
| very low | manual ranging, slow beeper, AC V specified only at 50/60 Hz, thick probes | generic "830"-series meters |
| low | auto-ranging, fast beeper, true RMS on many models, AC V specified to 400 Hz-1 kHz | mid-range models from makers such as UNI-T, Aneng, Owon, Brymen |
| medium to high | calibrated, wide AC bandwidth, good probes, long warranty | professional meters (Fluke, Keysight, Brymen's upper range and similar) |

The basic meter you already have is fine for every continuity and DC check here. Check its AC frequency range in
the manual before relying on it for output levels.

## Using the three modes

### Continuity

1. Player **off** (screen dark), USB unplugged.
2. Turn the dial to the continuity symbol (a speaker or sound-wave icon). Touch the probe tips together: the meter
   should beep at once and show close to 0 Ω.
3. Touch point A with one probe and point B with the other. A steady beep with a reading of a few ohms means
   "connected".
4. Then swap the probes and check again. A beep in only one direction, or a reading of several hundred ohms, usually
   means a path through a semiconductor (a chip's protection diode or a transistor), not a copper connection. If in
   doubt, use the diode test: a direct connection reads near 0 V, a diode path reads 0.3-0.7 V.

A beeper typically sounds below about 30-50 Ω; read the number, not only the beep. A resistor in series (for example
a 0 Ω or 22 Ω series resistor on a signal line) still counts as connected for our purposes.

### DC volts

1. Player **on**.
2. Black probe on a `G` pad or the USB-C connector's metal shell. If you can, clip it there (a small hook clip, or
   a probe held under a piece of tape) so only one hand moves.
3. Red probe on the point under test. Read: about 3.3 V = high, under about 0.4 V = low. A value in between (for
   example 1.6 V) means the line is switching fast (a clock or data; the meter shows the average) or is floating.
4. Lift the red probe before moving it to the next point.

### AC volts

The meter shows the RMS value of an AC signal. For audio:

- **Frequency range:** many basic meters are only accurate at mains frequency or up to 400 Hz, and read low at
  1 kHz. If the manual specifies AC V only up to 400 Hz, use a 400 Hz (or lower) test tone instead of 1 kHz.
- **Load:** measure across a 32 Ω resistor, not open circuit and not on headphones on someone's head
  ([audio_load.md](audio_load.md)).
- **What to compare:** the absolute value tells the output voltage; for comparing two settings (low vs high gain)
  the ratio is what matters, and even a meter with a poor frequency response gives a usable ratio at one fixed
  frequency.

## AP30 procedures

Where things are on the board: [board_ap30.md](../hardware/board_ap30.md) (pin table, test pads, chip positions)
and [photos.md](../hardware/photos.md). The SoC is a BGA: its balls are under the chip and can't be probed. For any
SoC pin, probe a **via or a component pad on the same trace**, found by following the trace in a macro photo.

### Jack detect switches

**Question:** which jack has a detect switch, and does it open or close when a plug goes in? On the AP30 the 3.5 mm
detect line is GPIO0_13 (0 = empty, 1 = plugged) [measured], but no SoC input or DAC register tried so far reacts
to a 4.4 mm plug [measured; [audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md)].

1. Player off, case open, board side with the jacks facing you.
2. Look into each jack with a magnifier: besides the contacts that touch the plug's tip, rings and sleeve, a detect
   switch is a contact that a plug pushes aside. Its solder pin is usually at the back or side of the jack body.
3. With no plug in: continuity from each jack solder pin to `G`. Note which pins beep.
4. Insert a plug (an unconnected plug or the breakout from [audio_load.md](audio_load.md)) and repeat. A pin that
   changes between "beep" and "no beep" is a detect switch to ground. A pin that changes its connection to another
   jack pin is a switch between two contacts.
5. For the 4.4 mm jack, also follow the detect pin's trace: does it reach a via near the SoC (an SoC input), a
   resistor, or a chip other than the SoC?

Record for each jack: which pin, open or closed with a plug, and where the trace goes.

### Wheel press

**Answered** [measured]: the wheel's push switch is the PLAYON power-key input ([input.md](../hardware/input.md)).
The method, for reference or for a second unit: player off, find the encoder's two switch pins (the pair that
beeps while the wheel is pressed); then player on, DC V on one of them: it sits at 0 V and rises to the supply when
the wheel is pressed.

### `TX` pad to the Bluetooth chip

**Question:** is the `TX` test pad the SoC's UART1 transmit line (GPIO2_16), which also carries the boot loader's
console [AP30, [board_ap30.md](../hardware/board_ap30.md#test-pads)]? The USB-serial check in
[usb_serial.md](usb_serial.md#the-boot-loader-console) answers it directly; this is the no-power alternative.

1. Player off.
2. Find the receive pin of the JieLi Bluetooth chip (QFN-32, board side B, top left in the jacks-at-bottom view
   [AP30]). Its pinout is not public, so test the chip's edge pins one at a time.
3. Continuity from `TX` to each of them. A beep with a few ohms on exactly one pin identifies the line.

### MCLK to the DAC

**Question:** is the SoC's I2S master clock pin (GPIO1_0) wired to the CS43198, or does the DAC run only from its own
24.576 MHz crystal [AP30, [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md)]?

1. Player off.
2. Find the DAC's crystal (next to the CS43198, centre of side A). The crystal's two pads go to the DAC's XTI and
   XTO pins.
3. Continuity from each crystal pad to any via on the trace that leaves the SoC from GPIO1_0's position (ball G1).
   If you can't trace it, an oscilloscope on the crystal pad during playback is the alternative
   ([oscilloscope.md](oscilloscope.md)).

No connection means the DAC is clocked by its crystal only. It does not need this clock while its crystal runs: the sound
goes on with GPIO1_0 held high [AP30, device test with a custom image, one unit, 2026-12-27]. Only the wiring is open.

### GPIO levels in stock modes

**Question:** what GPIO2_14 does, and which parts the other audio lines act on. A test image answered the audio
roles [measured]: GPIO1_4 = amplifier enable (1 = on), GPIO2_1 = mute (1 = muted), GPIO0_12 = source switch (1 =
away from the RKNanoD path), GPIO2_2 = DAC power; switching GPIO2_14 high had no audible effect. The
firmware drives each line in a known pattern [AP30, [audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md)], so the
level at the pin is known in advance; the useful part is **finding where each line goes** and what changes on that
part when the line switches.

1. Player off: find a via or pad on each line's trace (macro photo, then continuity to the via you think it is).
2. Player on. Black probe clipped to `G`.
3. Measure each line in each mode and fill in a table: idle menu, playing, paused, Bluetooth on, USB DAC mode, File
   Transfer mode.
4. At the far end of each trace (a regulator's enable pin, the amplifier, the Realtek chip, an analogue switch),
   measure the supply or enable pin of that part in the same modes. A part whose supply appears and disappears with
   the line is what the line controls.

### RTC wiring

**Question:** is the RTC powered from the battery or a switched rail, and are its interrupt and clock-out pins
used [AP30, [rtc.md](../hardware/rtc.md)]? The RTC is the AnalogTek AT85163S (8-pin MSOP, side A right of the
storage chip); if it has the pinout of the PCF85163, whose number it follows, pin 3 = INT, pin 7 = CLKOUT and
pin 8 = VDD [?].

1. Player off.
2. Pin 8 (VDD): continuity to `BAT+` would mean battery-powered (keeps time when off); to a regulator output, a
   switched rail. **Measure resistance, don't rely on the beep,** and never touch pin 8 and a neighbouring pin
   together.
3. Pins 3 and 7: follow the traces. A trace to a via near the SoC means the pin may be wired to a GPIO (alarm
   wake-up would be possible); a pin with no trace is unused.

### Output level (AC volts)

**Question:** the output level at "high" and "low" gain. "Low" uses a register value the DAC datasheet calls
reserved [AP30 + DS, [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md#gain-output-full-scale)].

1. Make a test file: a 400 Hz or 1 kHz sine at −20 dBFS, 44.1 kHz ([audio_recording.md](audio_recording.md#test-files)
   has commands). −20 dBFS keeps the level well inside the amplifier's limits.
2. Connect the 3.5 mm breakout with a 32 Ω load on each channel ([audio_load.md](audio_load.md)).
3. Meter on AC V, probes across the left channel's load resistor (tip to sleeve).
4. Volume 0, start playback, then raise the volume to maximum in steps while watching the reading.
5. Note the reading at maximum volume at "high" gain, then at "low" gain. Repeat on the right channel.
6. The ratio between the two readings gives the gain step in dB: 20 × log10(V_high / V_low).

For the 4.4 mm output, measure across the load between the channel's + and − contacts, never from one of them to
ground ([audio_load.md](audio_load.md#balanced-44-mm)).

## Common mistakes

- **Measuring continuity on a powered board.** Readings are meaningless and the meter's test current flows into live
  circuits. Switch off first.
- **Trusting a beep through a chip.** A protection diode or an enabled transistor can beep. Swap the probes and
  compare, or use diode mode.
- **Probe slips between two pins.** The commonest cause of damage on small boards. Use sharp tips, support your hand,
  and never slide a probe along a row of pins.
- **Reading AC volts outside the meter's frequency range.** The reading is low, not wrong in an obvious way.
- **A flat battery in the meter.** Low readings and a weak beep; many meters show a battery symbol.
- **Leaving the dial on current (A or mA)** and then probing a voltage. In current mode the meter is a short circuit.
  Always set the dial before touching the board.

## Safety

- The AP30 runs at 3.3 V and 5 V (USB) and the battery is 3.8 V: there is no shock hazard. The hazards are to the
  board: shorts from a slipping probe, and a meter left in current mode.
- Never short the battery or `BAT+` to anything. A lithium cell can deliver a large current into a short, heating
  traces and the cell.
- Keep the meter's probes on the board's signal points; don't measure inside the USB charger.

## Sources

- Board facts: [board_ap30.md](../hardware/board_ap30.md), [rtc.md](../hardware/rtc.md),
  [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md), [audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md),
  [input.md](../hardware/input.md).
- RTC pinout: assumed from NXP's PCF85163; no AnalogTek AT85163S datasheet was found [?].
