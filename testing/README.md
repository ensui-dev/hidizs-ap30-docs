# Test equipment

Status: draft, 2026-11, updated 2026-12

Some open questions about the AP30 can't be answered from the firmware or by a test image, only by measuring the
board. Examples: which jack has a detect switch, how much current the charger draws, what the boot loader prints on
its console pad, how loud each sample rate comes out. This section covers the instruments for those checks: what
each one is, what it answers for the AP30, the kinds of products on the market, how to use it on this board step by
step, and the mistakes and safety points that matter on a small, battery-powered board.

**No instrument here writes to the player.** Every check reads a voltage or a signal, or plays audio through the
stock firmware. The two ways to do real damage are bridging two pads with a probe tip and pushing too much level
into an audio input (or into your ears). The rules below cover both.

Tags: **[AP30]** firmware V1.7.8 or the device · **[DS]** a datasheet · **[EM]** Echo Mini · **[WEB]** public
source · **[?]** guess · **[measured]** on a device. General instrument advice is common practice and carries no
tag. Facts about the AP30 carry the usual tags and link to the page where they live.

## Contents

- [Pages](#pages)
- [Where to start](#where-to-start)
- [Probing rules for the AP30 board](#probing-rules-for-the-ap30-board)
- [The checks and the tools they need](#the-checks-and-the-tools-they-need)
- [Price bands](#price-bands)
- [Sources](#sources)

## Pages

| Page | Instrument | Main AP30 uses |
|---|---|---|
| [multimeter.md](multimeter.md) | digital multimeter: continuity, DC volts, AC volts | jack detect switches, GPIO levels in stock modes, the MCLK and RTC wiring, output level |
| [audio_load.md](audio_load.md) | dummy load (32 Ω resistors) and jack breakouts | output level and audio tests without headphones on anyone's head |
| [usb_serial.md](usb_serial.md) | 3.3 V USB-serial adapter, thin wire or pogo pin | the boot loader's console on the `TX` pad, the Bluetooth link |
| [usb_power_meter.md](usb_power_meter.md) | inline USB-C power meter | charge current and supply current in each mode |
| [audio_recording.md](audio_recording.md) | USB audio interface or line input, spectrum analysis | pitch and level per sample rate, gaps at track changes |
| [logic_analyser.md](logic_analyser.md) | 8-channel logic analyser with sigrok / PulseView | DAC I2C and I2S traffic, UART decoding |
| [oscilloscope.md](oscilloscope.md) | oscilloscope (optional): bench, USB or handheld | storage clock, the panel's TE pin, the 8 s reset |
| [hand_tools.md](hand_tools.md) | probe tips, magnifier, soldering iron, ESD protection | every check that touches the board |

## Where to start

| Order | Get | Why first | Rough cost |
|---|---|---|---|
| 1 | a multimeter (any basic auto-ranging one) | answers the most open questions alone; needed to check every other setup | low |
| 2 | fine probe tips, a magnifier, an ESD strap | the board's pads are small; a probe that slips is the main risk | low |
| 3 | 32 Ω resistors and a 3.5 mm plug breakout | makes every audio check safe; costs almost nothing | very low |
| 4 | a 3.3 V USB-serial adapter | a console for the boot loader and every future test image | very low |
| 5 | an inline USB-C power meter | charge and supply current in one step | low |
| 6 | a USB audio interface with a line input | pitch, level and gap measurements of the stock firmware | medium |
| 7 | a logic analyser | DAC traffic in USB DAC mode; decoding buses | low |
| 8 | an oscilloscope | only for the fast or analogue questions; everything above comes first | medium to high |

Items 1-5 together cost less than most headphones. The oscilloscope is the only expensive item, and only three
checks need it.

## Probing rules for the AP30 board

These apply to every page in this section.

1. **Continuity and resistance only with the player off.** Hold Power until the screen goes dark and unplug USB.
   An ohmmeter drives its own small current into the circuit. On a live board that reading is wrong, and on a
   sensitive pin it can do harm.
2. **The battery stays connected** (it is soldered, and nothing here needs it removed). "Off" means the regulators
   are off; the battery nets (`BAT+`, the charger input side) are still live. Don't take continuity readings from a
   battery net, and never short `BAT+` to anything [AP30, [board_ap30.md](../hardware/board_ap30.md)].
3. **Voltages only with the player on.** Black probe on a `G` pad or the USB-C connector's metal shell, red probe on
   the point under test.
4. **One point at a time.** Rest the heel of your hand on the table, touch, read, lift. Never let a tip rest across
   two pads or two pins; on this board a slip between neighbouring pins is the most likely way to cause damage.
5. **Static:** work on a non-slippery, non-plastic surface, wear a grounded wrist strap or touch grounded metal
   before handling the board, and hold it by the edges ([hand_tools.md](hand_tools.md#esd-protection)).
6. **Never short `CLK` to ground on a working player.** That is a MaskROM entry trick from Rockchip reference
   boards, untested on the AP30 and not needed for recovery
   ([board_ap30.md](../hardware/board_ap30.md#test-pads), [recovery.md](../guides/recovery.md)).
7. **Audio: no headphones on your head during tests.** Use the 32 Ω dummy load, start at volume 0, and raise it in
   small steps ([audio_load.md](audio_load.md#hearing-safety)).
8. **The display cable is fragile.** If you unplug the panel's flex cable, lift the connector's latch flap first;
   never pull the cable out of a closed latch.

Where the pads are: [board_ap30.md § Test pads](../hardware/board_ap30.md#test-pads). Opening the case:
[photos.md](../hardware/photos.md).

## The checks and the tools they need

Every check below works with the stock firmware: no test image and no write to the player. Questions about firmware
*behaviour* (rather than board wiring) can often be tried first without a device in the AP30 emulator
([community_projects.md](../related/community_projects.md#ap30-ap30emu)). "Status" is the state
on 2026-12-27.

| Check | Answers | Tools | Status | How |
|---|---|---|---|---|
| Loader console on the `TX` pad | is `TX` the loader's serial output; what the loader prints at boot | USB-serial adapter | open | [usb_serial.md](usb_serial.md#the-boot-loader-console) |
| `TX` pad wiring (alternative) | is `TX` = GPIO2_16 | multimeter (continuity) | open | [multimeter.md](multimeter.md#tx-pad-to-the-bluetooth-chip) |
| Bluetooth link capture | what the firmware sends the Bluetooth chip | USB-serial adapter | open | [usb_serial.md](usb_serial.md#capturing-the-bluetooth-link) |
| Output level per gain setting | what "low gain" (a value the DAC datasheet calls reserved) produces | dummy load + multimeter (AC V), or a recorder | open | [multimeter.md](multimeter.md#output-level-ac-volts), [audio_recording.md](audio_recording.md#output-level) |
| Speed at each sample rate | do 11.025 / 22.05 / 64 / 128 kHz files play at the right pitch | recorder + spectrum | partly answered by a test image: 44.1 / 48 / 88.2 / 96 / 192 kHz exact, 176.4 kHz 0.68 % fast [measured]; the stock firmware with real files is still worth a recording | [audio_recording.md](audio_recording.md#pitch-per-sample-rate) |
| Gap at track changes | silence and fade lengths per format and source | recorder | open (V1.8.3 gapless FLAC → FLAC is confirmed [AP30]) | [audio_recording.md](audio_recording.md#gaps-at-track-changes) |
| Charge current, charger part | how fast it charges; whether GPIO1_0 matters for charging | USB-C power meter, magnifier | open | [usb_power_meter.md](usb_power_meter.md) |
| Jack detect switches | which jack has a switch, and whether it opens or closes on insertion; the 4.4 mm detect | multimeter (continuity) | open: 3.5 mm detect = GPIO0_13 [measured]; 4.4 mm not found; both jacks play at once [measured] | [multimeter.md](multimeter.md#jack-detect-switches) |
| Wheel press = PLAYON | is the wheel's push switch the power key input | multimeter (DC V) | **answered**: yes [measured] ([input.md](../hardware/input.md)) | [multimeter.md](multimeter.md#wheel-press) |
| Storage clock on the `CLK` pad | is `CLK` the internal storage clock | oscilloscope | open | [oscilloscope.md](oscilloscope.md#storage-clock-on-the-clk-pad) |
| MCLK to the DAC | is the SoC's I2S master clock (GPIO1_0) wired to the DAC | multimeter (continuity) or oscilloscope | wiring open; the DAC does not need it while its crystal runs [measured] | [multimeter.md](multimeter.md#mclk-to-the-dac) |
| GPIO roles in stock modes | what GPIO2_14 does; which parts the other lines act on; behaviour in Bluetooth and USB DAC mode | multimeter (DC V), or oscilloscope | mostly answered by a test image: GPIO1_4 = amp enable, GPIO2_1 = mute, GPIO0_12 = source switch, GPIO2_2 = DAC power [measured]; GPIO2_14 open | [multimeter.md](multimeter.md#gpio-levels-in-stock-modes) |
| RTC wiring | how the RTC is powered; are its interrupt and clock-out pins used | multimeter (continuity) | open | [multimeter.md](multimeter.md#rtc-wiring) |
| Panel flex pinout and TE | which flex pins carry RD and TE; is TE wired to the SoC | multimeter, oscilloscope | open | [oscilloscope.md](oscilloscope.md#panel-te-pin) |
| Who sets up the DAC in USB DAC mode | the SoC or the Realtek chip | logic analyser | open | [logic_analyser.md](logic_analyser.md#dac-traffic-in-usb-dac-mode) |
| 8 s reset source | does the long-press reset cut the supply or pull the SoC reset | oscilloscope (2 channels) | open | [oscilloscope.md](oscilloscope.md#the-8-s-reset) |

The most useful first five: the loader console (it serves every later test image too), output level and speed (three
audio questions with one setup), charge current, the jack switches, then the track-change gaps.

## Price bands

Prices vary a lot by region and change often, so this section uses bands instead of figures: **very low** (a few
euros), **low** (tens of euros), **medium** (around a hundred to a few hundred), **high** (several hundred and up).
Each tool page lists what each band buys. Brand names on these pages are examples of a category, not
recommendations; nothing here is sponsored or affiliated.

## Sources

- Board, pads and pins: [board_ap30.md](../hardware/board_ap30.md); audio output:
  [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md), [audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md);
  power: [power.md](../hardware/power.md).
- The checks are the hardware checks from the project's test plan, rewritten for this collection.
- Instrument practice: [sigrok wiki](https://sigrok.org/wiki/Main_Page),
  [Audacity manual](https://manual.audacityteam.org/).
