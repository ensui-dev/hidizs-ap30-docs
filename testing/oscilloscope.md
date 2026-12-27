# Oscilloscope

Status: draft, 2026-11, updated 2026-12

An oscilloscope draws a voltage against time. It shows what a meter can't (a clock's frequency and shape, a short
pulse, the order in which two signals change) and what a logic analyser can't (the analogue level, ringing, a
supply that sags). For the AP30 it is **optional**. Only three checks need one:

- **The `CLK` test pad:** is it the internal storage clock?
- **The panel's TE pin:** does it pulse, and does it reach the SoC?
- **The ~8 s long-press reset:** does it cut the supply or pull a reset line?

Get everything else on the [index page](README.md#where-to-start) first.

Tags: as in [README.md](README.md).

## Contents

- [What it answers for the AP30](#what-it-answers-for-the-ap30)
- [Kinds of oscilloscope](#kinds-of-oscilloscope)
- [The numbers that matter](#the-numbers-that-matter)
- [Probes](#probes)
- [Ground clip rule](#ground-clip-rule)
- [First use: the probe compensation check](#first-use-the-probe-compensation-check)
- [Storage clock on the `CLK` pad](#storage-clock-on-the-clk-pad)
- [Panel TE pin](#panel-te-pin)
- [The 8 s reset](#the-8-s-reset)
- [Common mistakes](#common-mistakes)
- [Sources](#sources)

## What it answers for the AP30

| Check | Signal | Scope needed | Status |
|---|---|---|---|
| [Storage clock on `CLK`](#storage-clock-on-the-clk-pad) | up to 24-50 MHz clock | ≥ 100 MHz bandwidth | open |
| [Panel TE pin](#panel-te-pin) | ~60 Hz pulse (frame rate 59.95 Hz [measured]) | any | open |
| [8 s reset](#the-8-s-reset) | two slow signals, single event | any with 2 channels and single-shot trigger | open |
| MCLK at the DAC (alternative to continuity) | 11-24 MHz clock | ≥ 100 MHz | open ([multimeter.md](multimeter.md#mclk-to-the-dac)) |
| Charger type (switching or linear) | 0.5-3 MHz square wave on the inductor | ≥ 20 MHz | open ([usb_power_meter.md](usb_power_meter.md#identifying-the-charger-part)) |

## Kinds of oscilloscope

| Kind | Band | Typical spec | Fits the AP30 checks? |
|---|---|---|---|
| Pocket / handheld single-channel units | low | 1 channel, 10-20 MHz analogue bandwidth, small screen | TE pulse and charger only; no 2-channel reset check |
| USB scopes (PC-based) | low to medium | 2 channels; cheap ones 20 MHz, better ones 100-200 MHz; uses the computer's screen | cheap ones: TE and reset; 100 MHz+ models: everything. Their ground is the computer's ground (see [Ground clip rule](#ground-clip-rule)) |
| **Entry bench scopes** | medium | 2-4 channels, 50-200 MHz, 1 GS/s, deep memory, decoders | everything here; the usual choice (makers such as Rigol, Siglent, Owon, Hantek) |
| Higher-end bench scopes | high | 350 MHz and up, better probes | more than needed |

A 2-channel, 100 MHz bench scope covers all the checks above. Many entry models can be software-unlocked to more
bandwidth, but the specified bandwidth is what to plan with.

## The numbers that matter

| Spec | Rule of thumb | For the AP30 |
|---|---|---|
| **Bandwidth** | ≥ 3-5 × the signal's frequency to see a square wave's shape; ≥ 1 × to see that it exists | 24 MHz storage clock: 100 MHz to see its shape, 50 MHz to measure its frequency |
| **Sample rate** | ≥ 4-5 × the bandwidth | 500 MS/s - 1 GS/s per channel |
| Memory depth | long captures at high sample rates | the 8 s reset needs a slow timebase, so any depth works |
| Channels | 2 to see the order of two signals | the 8 s reset needs 2 |
| Trigger | edge trigger with **single** mode | catches one event and freezes it |

## Probes

- Use the supplied **passive 10× probes** with the switch set to **×10** (and the scope's channel set to ×10).
  At ×1 the bandwidth drops to a few MHz.
- **Short ground:** the long ground lead with a crocodile clip picks up ringing on fast signals. For clocks, use the
  small ground spring that comes with most probes (a coil that slips over the probe tip and touches a nearby ground
  pad), or a short wire to the nearest `G`.
- A probe hook won't hold on a 1 mm pad. Hold the bare tip on the pad, or solder a short tack wire and hook onto
  that ([hand_tools.md](hand_tools.md#tack-wires)).

## Ground clip rule

The ground clip of a mains-powered bench scope is connected to **mains earth**, and a USB scope's ground is the
computer's ground.

- On the AP30 that's harmless as long as the clip goes to a ground point (`G` pad, USB-C shell). The player is
  battery-powered or powered from a USB port that shares the same earth.
- **Never clip the ground to a signal**, and never to the L− or R− contact of the 4.4 mm output. A balanced output
  has no ground on those contacts, and the clip shorts one half of the amplifier to earth. To look at a balanced
  output, probe L+ and L− with two channels (ground clips on the jack's ground contact) and use the scope's math
  function A − B.

## First use: the probe compensation check

Every scope has a small square-wave output on the front ("CAL" or "Probe comp", usually 1 kHz).

1. Connect the probe tip to it and the ground clip to the ground tab next to it.
2. Press **Auto** (or set 1 V/div, 500 µs/div).
3. The square's corners should be sharp. Overshoot or rounded corners: turn the small screw on the probe (or the
   connector) until the corners are flat.

Do this once for each probe; it makes every later reading trustworthy.

## Storage clock on the `CLK` pad

**Question:** is the `CLK` test pad (board side B, next to a `G` pad) the internal storage clock [AP30,
[board_ap30.md](../hardware/board_ap30.md#test-pads)]? The boot loader runs the internal chip at 24 MHz [measured,
[storage.md](../hardware/storage.md)].

> **Warning:** never short `CLK` to ground at power-on. That's a MaskROM entry trick on Rockchip reference boards,
> untested on the AP30 and not needed for recovery.

1. Player off. Probe ×10, ground spring or a short ground to the `G` beside `CLK`.
2. Scope: 1 V/div, 50 ns/div, trigger on the rising edge at about 1.6 V, mode **Normal**.
3. Hold the tip on `CLK`, then power on and start playback (the stock firmware reads the internal storage often while
   playing from it).
4. Expect **bursts** of a clock while the storage is read, and quiet in between. Use the scope's frequency
   measurement on a burst.

A 24 MHz (or 400 kHz during identification) clock in bursts confirms the pad. Nothing at all: not this line, or the
probe isn't making contact.

## Panel TE pin

**Question:** the display controller's tearing-effect (TE) output is switched on by the firmware but read by no
known SoC pin [AP30, [display.md](../hardware/display.md)]. Is it on the panel's flex cable, and does it reach the
board? A wired TE line would allow tear-free drawing.

1. Player off. Find the TE pin: with the flex cable unplugged (**lift the connector's latch flap first**), continuity
   from the flex connector's pins to vias on the board side gives the pinout
   ([multimeter.md](multimeter.md#continuity)). The panel's pin list is not public, so expect several candidates.
2. Re-seat the flex and close the latch. Player on, showing the menu.
3. Scope: 1 V/div, 5 ms/div, trigger on a rising edge at about 1.6 V.
4. Probe each candidate connector pad. TE is a short pulse at the frame rate: one pulse every ~16.7 ms (59.95 Hz
   [measured]).
5. If found, follow the line on the board: does it end at a via near the SoC (wired to a GPIO), or nowhere?

## The 8 s reset

**Question:** about 8 s after Power is pressed, an external circuit resets the player, and it repeats every ~10.5 s
while the key is held [measured, [power.md](../hardware/power.md#the-8-s-long-press-reset)]. Does it cut the
supply, or does it pull the SoC's reset line?

1. Find two points (player off, macro photos and continuity): the SoC's **3.3 V supply** (a regulator output or a
   large capacitor near the SoC) and, if you can trace it, the **SoC reset line** (often a capacitor and resistor
   near the SoC). A via on POWERHOLD (GPIO2_6) is a useful third point.
2. Channel 1 on the supply, channel 2 on the reset line (or POWERHOLD), grounds on `G`.
3. Scope: 1 V/div both channels, **1 s/div** (or roll mode), trigger on channel 2's falling edge, mode **Single**.
4. Player on. Press and hold Power, and keep holding past 8 s.
5. Read the frozen trace:
   - The supply drops to 0 and comes back → a **power cut**.
   - The supply stays and the reset line pulses low → a **reset pulse**.
   - Zoom in on the edge to see the order (which signal changes first) and the pulse width.

## Common mistakes

- **Probe on ×1** (or scope set to ×1 with a ×10 probe): wrong amplitude, low bandwidth.
- **Long ground lead on a fast clock**: ringing that looks like a fault.
- **Auto trigger on a single event**: the screen keeps refreshing and the event is lost; use Single.
- **Too little bandwidth**: a 24 MHz clock on a 20 MHz scope shows as a small sine, or nothing.
- **Ground clip on a balanced output leg**, or on anything that isn't ground.

## Sources

- Board facts: [board_ap30.md](../hardware/board_ap30.md), [storage.md](../hardware/storage.md),
  [display.md](../hardware/display.md), [power.md](../hardware/power.md).
