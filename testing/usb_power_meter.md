# USB-C power meter

Status: draft, 2026-11, updated 2026-12

An inline USB power meter is a small dongle that sits between a charger (or computer) and the device, and shows the
voltage, current and power on the cable, plus the energy that has passed through it. For the AP30 it answers two
questions:

- **How fast does the player charge?** The charger part on the board isn't confirmed, and the firmware doesn't set
  the charge current.
- **Does the player take current in USB DAC mode?** The firmware holds the suspected charge-control line low in that
  mode.

It also gives the supply current in each stock mode, a useful baseline for future firmware.

Tags: as in [README.md](README.md).

## Contents

- [What it answers for the AP30](#what-it-answers-for-the-ap30)
- [Choosing a meter](#choosing-a-meter)
- [Procedure: charge and supply current](#procedure-charge-and-supply-current)
- [Reading the numbers](#reading-the-numbers)
- [Identifying the charger part](#identifying-the-charger-part)
- [Common mistakes](#common-mistakes)
- [Sources](#sources)

## What it answers for the AP30

| Question | Known so far | Status |
|---|---|---|
| Charge current and time to full | no firmware control: the charger sets its own current [AP30]; reviewers report about 1 h on a fast charger, 3-4 h from a PC port [WEB] | open |
| Charging in USB DAC mode | the firmware keeps GPIO1_0 low there, and the vendor says DAC mode and charging are separate [AP30 + WEB] | open (measure) |
| What GPIO1_0 does | driven high when a charger or host is attached [AP30]; role [?] | open |
| Supply current per mode | none published | open |

Facts and the GPIO roles: [power.md § Charging](../hardware/power.md#charging).

## Choosing a meter

| Band | What you get | Notes |
|---|---|---|
| very low | USB-A in/out meter with a small display, 10 mA resolution | needs a USB-A to C cable to the AP30; fine for charge current |
| low | **USB-C in/out meter** with 1 mA resolution, energy (mAh / Wh) counter, data lines passed through | the right tool: use it with the cable you normally charge with |
| low to medium | a meter with a recording app or PC logging, PD protocol decoding | logging a whole charge curve |
| medium | a USB-C "PD analyser" | not needed: the AP30 charges from 5 V (no fast-charge protocol is known [?]) |

What to check before buying:

- **Data pass-through.** USB DAC mode and File Transfer need the data lines (USB 2.0 D+ / D−) to pass through.
  Most meters pass USB 2.0 data; some cheap ones don't.
- **Low-current resolution.** Some meters show 0.00 A below 10-20 mA. That's fine for charging, too coarse for
  standby.
- **Its own draw.** The meter powers itself from the cable; good ones exclude that from the reading.

## Procedure: charge and supply current

1. Connect: charger or computer → meter → USB-C cable → AP30. Note what you used: charger model or PC port.
2. **Charging curve:** start with a low battery (the UI shows one bar or less). Plug in with the player off. Every
   10 minutes, note voltage, current and the meter's mAh counter until the current drops to near zero. Note the
   time when the UI shows "full".
3. **Modes**, with the battery around half charged. Let each reading settle for 30 s:

| Mode | Note |
|---|---|
| player off, charging | baseline charge current |
| idle in the menu, screen on | charging + system |
| playing (wired, a fixed volume) | charging + playback |
| screen off while playing | backlight's share |
| Bluetooth playing | the JieLi chip's share |
| USB DAC mode, playing from the computer | does charging stop? |
| File Transfer mode | charging + USB disk |

4. Repeat the USB DAC row with a full battery and a low one: if the current stays low with a low battery, charging
   is off in that mode.

## Reading the numbers

- **Charging is constant current, then constant voltage.** A lithium charger first holds a fixed current (the
  "charge current"), then holds the cell's full voltage and lets the current fall (4.23-4.26 V was read here while charging [AP30, device
  test with a custom image, one unit, 2026-11-29]). The flat part of the curve is the number to
  report; the tail is the termination.
- **Capacity check:** the mAh counter over a full charge from empty is roughly the battery's usable capacity plus
  losses. The cell is rated 1200 mAh at 3.8 V [AP30, cell label]; the meter counts at 5 V, so expect a smaller mAh
  figure at 5 V for the same energy (compare Wh, not mAh).
- **Mode deltas:** subtract the "player off, charging" baseline from each mode to estimate what that mode draws,
  as long as the charger isn't at its limit.

## Identifying the charger part

The charger IC isn't confirmed. The best candidate is `70562B` (earlier read `705628`), whose marking fits a Southchip SC70562B linear Li-ion charger (4.35 V, 800 mA) [WEB, ?],
an 8-lead part behind the battery pads. A leadless part marked `DP1 165` with a power inductor beside it (side A, right
edge) remains possible [AP30, [power.md](../hardware/power.md#charging)].

1. Take sharp macro photos of each candidate (top marking and surroundings): see
   [hand_tools.md](hand_tools.md#magnification-and-photos).
2. A **switching charger** has an inductor and switches at hundreds of kHz to MHz; an oscilloscope on the inductor's
   pad while charging shows a square wave ([oscilloscope.md](oscilloscope.md)). A **linear charger** has no
   inductor and gets warm at high current.
3. With the player off, continuity from the candidate's pins to a via on GPIO1_0's trace (ball G1) or GPIO2_3's
   trace (ball B1) shows which pin is the enable or status line ([multimeter.md](multimeter.md#continuity)).

## Common mistakes

- **A meter that blocks data**, then "USB DAC mode doesn't work": it's the meter, not the player.
- **Judging the charge current from the end of a charge**: the current falls on purpose near full.
- **Comparing mAh across voltages**: compare Wh.
- **A weak charger or port** limiting the current: try a known good charger before concluding the player limits it.

## Sources

- Charging facts: [power.md](../hardware/power.md#charging), [usb.md](../hardware/usb.md).
