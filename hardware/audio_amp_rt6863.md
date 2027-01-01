# Headphone amplifier: Richtek RT6863 and the output stage

Status: draft, 2026-11, updated 2026-12

After the CS43198 DAC, the analog signal goes through a **Richtek RT6863** headphone amplifier to **two jacks**:
a 3.5 mm single-ended output and a 4.4 mm balanced output (vendor spec). The amplifier sits on board side B between
the left jack and the USB-C connector. By its listing it is a **dual audio op amp with an enable pin**, not a headphone
driver with its own pop suppression [WEB]. Its datasheet was not found, so details are inferred from the board and from
what the firmware switches. The firmware detects headphones with two GPIOs but
treats them as one event: it does not know which jack is in use. This page collects what is known about the analog
output stage.

Tags: **[AP30]** firmware V1.7.8 or the device · **[DS]** a datasheet · **[EM]** Echo Mini · **[WEB]** public
source · **[?]** guess.

![Small leadless chip printed 6863D, surrounded by capacitors.](../images/parts/rt6863.jpg)

*Richtek RT6863 headphone amplifier (marked 6863D), side B, between the left jack and USB-C. [AP30]*

![Two black headphone jack housings with a USB-C socket between them, board sitting in the back shell.](../images/parts/jacks.jpg)

*The two headphone jacks on the USB edge, side B: left gold-plated (plastic mark Y), right larger (mark B), USB-C between them. [AP30]*

More photos: [photos.md](photos.md).

## Contents

- [Summary](#summary)
- [The RT6863](#the-rt6863)
- [Signal path](#signal-path)
- [Control and detect lines](#control-and-detect-lines)
- [The two jacks](#the-two-jacks)
- [Output power and battery life](#output-power-and-battery-life)
- [Bluetooth and the analog output](#bluetooth-and-the-analog-output)
- [Open questions](#open-questions)
- [Sources](#sources)

## Summary

| Item | Value | Tag |
|---|---|---|
| Amplifier | Richtek RT6863, marked `6863D`, 10 leads, 5 on each of two opposite sides [AP30 photo] | [AP30] marking; part name from the vendor spec [WEB] |
| Position | board side B, between the left jack and USB-C; no inductor around it, so not a switching (class-D or DC-DC) part | [AP30] |
| Datasheet | none public (Richtek site and distributors searched) | [WEB] |
| Outputs | 3.5 mm single-ended + 4.4 mm balanced ("true balanced" per a pre-release impression) | [WEB] vendor spec |
| Output power (vendor) | 61 mW + 61 mW @ 32 Ω (3.5 mm SE), 137 mW + 137 mW @ 32 Ω (4.4 mm BAL) | [WEB] |
| Gain | "High / Low" setting acts on the **DAC** full-scale register, not on an amplifier pin (as far as known) | [AP30]; amp gain pin [?] |
| Headphone detect | GPIO2_8 + GPIO0_13, combined into one state | [AP30] |
| Enable / mute | GPIO1_4 = amplifier enable (1 = on), GPIO2_1 = mute (1 = muted), GPIO0_12 = source switch (1 = away from the RKNanoD path), GPIO2_2 = DAC power; GPIO2_14 no audible effect | behaviour [AP30]; roles [AP30, device test with a custom image, one unit, 2026-11-30] |

## The RT6863

- The marking `6863D` and the vendor's own spec text ("Richtek RT6863 amp") identify the part [AP30 + WEB].
- One reviewer once wrote that the AP30 pairs the CS43198 with "a separate SGM amplifier"; the same reviewer names
  the RT6863 in his AP30 review, and the board shows the RT6863, so this is most likely a slip [WEB]. Only open way
  it could hold: one of the unidentified parts near the jacks (`A80Q`, a 16-lead leadless part left of the RT6863, possibly a WSP6580Q audio switch [?])
  is an SG Micro part [?].
- **Type:** a dual audio op amp with an enable pin, by Richtek's product listing [WEB]. No inductor sits around it, which fits a
  linear part [AP30]. The data sheet of a similarly named part from another maker (Semiteh SRT6863) lists no gain pin, no
  pop suppression and ±2.5 to ±17 V supplies [WEB; whether that holds for the RT6863 ?]. Then external resistors set the gain,
  and protection against pops has to come from the mute line [?].
- Whether the RT6863 drives both outputs (four channels for balanced plus a single-ended pair) or whether the
  CS43198's own headphone stage drives one of them is not established [?]. The CS43198 has an integrated
  headphone output stage with a Class H supply that the firmware enables (`0x0B0000` = 0x1E, VP_LDO 3.0 V)
  [DS + AP30]; see [audio_dac_cs43198.md](audio_dac_cs43198.md).
- Unknown part near the gold jack: `A80Q`, 16-lead leadless, with a `K2N` SOT-23 beside it [AP30]. Best candidate by
  name and package: Will Semiconductor WSP6580Q, a hi-fi stereo SPDT audio switch with pop suppression (QFN1826-16L)
  [WEB, ?]; see [board_ap30.md § Chips and markings](board_ap30.md#chips-and-markings).

## Signal path

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}}}%%
flowchart LR
    DAC["CS43198<br/>(2 Vrms FS at high gain)"] -->|"HPOUT A/B (differential)"| AMP["RT6863"]
    AMP --> J44["4.4 mm balanced jack<br/>(larger barrel? [?])"]
    AMP --> J35["3.5 mm SE jack<br/>(smaller gold barrel? [?])"]
    DAC -.-> BT["JieLi Bluetooth chip analog input [?]<br/>(see Bluetooth below)"]
```

The diagram is a model: which outputs share which amplifier channels, and where the Bluetooth chip taps the signal,
have not been traced on the board [?].

## Control and detect lines

What the firmware does with each line [AP30], and what a test image measured by switching each line while a tone played [AP30, device test with a custom image, one unit, 2026-11-30]. The CS43198 kept answering on I2C in every case. Full pin table:
[board_ap30.md](board_ap30.md#pin-assignment-table).

| Pin (ball) | Behaviour | Candidate role |
|---|---|---|
| GPIO2_1 (A5) | **1 = muted**: set on volume 0, before a user stop, when leaving USB DAC mode, at player exit and power-off; cleared ~0.5 s after playback starts, on any non-zero volume while playing, and in USB DAC mode | **mute: 1 silences the output** [measured]; which part it acts on [?]; it doesn't silence Bluetooth [AP30, device test with a custom image, one unit, 2026-12]. On the Echo Mini this pin was the DAC reset [EM]; on the reference board it is the charger status pin [WEB] EVK |
| GPIO2_14 (B3) | high before the first DAC init and when idle; driven **low ~0.5 s after each track start**; high again on player exit | switching it high while playing has **no audible effect** [measured]; role open [?] |
| GPIO2_2 (B4) | 1 before the first DAC init; 0 when the player exits | **DAC power**: low = the CS43198 stops answering [AP30, device test with a custom image, one unit, 2026-11-30]; whether it also feeds the amplifier [?] |
| GPIO1_4 (J1) | 1 at the first music start and when entering USB DAC mode; 0 on player exit, in File Transfer and on leaving DAC mode | **amplifier enable, active high**: 0 while playing silences the output [measured] |
| GPIO0_12 (C6) | 0 for local playback (set again ~0.5 s after each start); 1 ~0.5 s after entering USB DAC mode | **output source switch**: 1 while playing silences the RKNanoD / CS43198 path [measured], fitting the hand-over to the ALC5686 in USB DAC mode; which part switches [?] |
| GPIO2_8 (A6) | input, pull-up; headphone detect | no reaction to either plug on the AP30 [AP30, device test with a custom image, one unit, 2026-11-29]; 4.4 mm on the Echo Mini [EM] |
| GPIO0_13 (B7) | input, pull-up; headphone detect | **3.5 mm jack**, 1 = plug in [AP30, device test with a custom image, one unit, 2026-11-29] |

Order at a playback start, as far as these lines go [AP30]: mute stays set from the previous stop → DAC volume →
DMA start → 80 ms wait → I2S on → about 0.5 s later GPIO0_12 low, 10 ms wait, GPIO2_1 low (unmute), GPIO2_14 low.
At player exit: GPIO1_4 = 0, GPIO2_1 = 1, DAC power-down, GPIO2_14 = 1, GPIO2_2 = 0. The DAC and amplifier stay
powered while the player is paused. Full behaviour: [../firmware/audio_playback.md](../firmware/audio_playback.md).

## The two jacks

| Item | Value | Tag |
|---|---|---|
| Physical | two jacks on the USB edge of board side B: left gold-plated with a smaller barrel, right larger; USB-C between them | [AP30] |
| Vendor spec | 3.5 mm single-ended + 4.4 mm balanced | [WEB] |
| Which is which | not readable from the board; the barrel sizes suggest left = 3.5 mm, right = 4.4 mm [?] | [?] |
| Detection | GPIO2_8 and GPIO0_13, polled every main-loop pass, **combined into one state** ("both low" vs "not both low"), 0.5 s debounce, one "headphone changed" event for either jack; the player pauses on it. Since GPIO2_8 reads 1 with or without either plug, the state never changes, so this pause never fires on the AP30 (code + measured levels; not tested on the device) | [AP30] |
| Jack identity in firmware | none: the firmware **does not tell the jacks apart**, and the DAC's own headphone detect is disabled | [AP30] |
| Both outputs live | **both jacks play at the same time**: a tone plays on the 4.4 mm jack alone and on both at once; nothing switches between them. The firmware has no single-ended / balanced setting either; the only output-stage choice is Gain (DAC register `0x080000`) | [AP30, device test with a custom image, one unit, 2026-11-30]; firmware [AP30] |
| Leftover | the volume routine reads both pins and discards the result | [AP30] |
| Polarity, pin-to-jack mapping | **3.5 mm = GPIO0_13**: 0 with the jack empty, 1 with a plug in. A 4.4 mm plug was **not found** among the inputs tried: neither GPIO2_8 nor any other GPIO0-2 input nor SAR-ADC channel 2-7 changed, both with the pins as the boot loader leaves them and with the stock pull-ups enabled (GPIO2_8 stays 1). The CS43198's own headphone-detect input, enabled in a later test, reported "unplugged" with either jack in, so it does not see the jacks either (2026-11-30). How, or whether, the 4.4 mm jack is detected is open | [AP30, device test with a custom image, one unit, 2026-11-29]; 4.4 mm [?] |
| Headset microphone | the vendor spec claims headset-mic compatibility; the small cylinder near the gold jack (≈ 3.2 mm across) is a microphone, and it belongs to the Realtek USB-audio chip: in USB DAC mode a computer sees a mono "AP30" capture device [measured, 2026-12-06]. The RKNanoD has no reachable recording path (code check) and no microphone on its own audio inputs (test image) ([board_ap30.md](board_ap30.md), [usb.md](usb.md#the-realtek-alc5686-usb-dac-mode)) | [WEB], [AP30], [measured] |

## Output power and battery life

| Figure | Value | Tag |
|---|---|---|
| Output power, 3.5 mm SE | 61 mW + 61 mW @ 32 Ω | [WEB] vendor spec (Head-Fi showcase text, repeated by 15+ reviews) |
| Output power, 4.4 mm BAL | 137 mW + 137 mW @ 32 Ω | [WEB] vendor spec |
| DAC full scale | 2 Vrms at high gain (`OUT_FS` 1.73 V + 1 dB) | [AP30 register value + DS] |
| Battery life, 3.5 mm | about 9.5-11 h measured by reviewers (moderate volume) | [WEB] |
| Battery life, 4.4 mm | about 7.5-9 h measured by reviewers | [WEB] |
| Battery life, Bluetooth | 7+ h measured by one reviewer; vendor 6-8 h | [WEB] |

Reviewers find the output power limiting for demanding headphones [WEB]. No firmware setting changes the amplifier
beyond the DAC's full-scale register [AP30].

## Bluetooth and the analog output

No digital audio path from the RKNanoD to the JieLi Bluetooth chip exists, the firmware raises the DAC level while a
receiver is connected, and Bluetooth loudness follows the analog gain setting. So the JieLi very likely digitises
the DAC / amplifier output with its own ADC [?]. On the Echo Mini two GPIOs route the analog signal to the module
[EM]; on the AP30 no GPIO changes when a link comes up, so the tap is probably permanent [?]. Whether the wired
outputs stay live during Bluetooth playback with the stock firmware has not been checked. With a custom image, muting
with GPIO2_1 silences the jacks but not Bluetooth, and Bluetooth needs the amplifier enabled (GPIO1_4 = 1)
[AP30, device test with a custom image, one unit, 2026-12], so the module gets its sound behind the
amplifier or from a line that depends on it [?]. Details: [bluetooth.md](bluetooth.md).

## Open questions

Measurement procedures for the board-level checks ([Test equipment](../testing/README.md)): [output level](../testing/multimeter.md#output-level-ac-volts), [jack detect switches](../testing/multimeter.md#jack-detect-switches), [dummy load](../testing/audio_load.md).

| Question | How it could be answered |
|---|---|
| RT6863 datasheet: pinout, gain pin, shutdown / mute pins, channel count | Richtek or a distributor; trace pins on the board |
| Does the RT6863 drive both jacks, or does the CS43198's own stage drive one? What is `A80Q`? | continuity from DAC outputs and amp pins to the jack contacts |
| Role of GPIO2_14 (GPIO1_4, GPIO2_1, GPIO0_12 and GPIO2_2 are measured); which parts GPIO2_1 and GPIO0_12 act on | continuity; or toggle each from a test image while playing a tone |
| How the 4.4 mm jack is detected (3.5 mm = GPIO0_13, 1 = plugged; no GPIO input or ADC channel tried reacts to 4.4 mm, with or without pull-ups, nor the DAC's detect input) | continuity from the 4.4 mm jack's switch contacts |
| Where exactly the JieLi takes its analog input (it needs GPIO1_4 = 1 and ignores the mute GPIO2_1); does the stock firmware mute the jacks during Bluetooth | continuity; listen on a wired headphone while streaming |
| Real output power and noise at both gains | measurement with a load and an analyser |

## Sources

- [AP30] analysis of firmware V1.7.8 (player start / stop pin sequences, headphone-detect polling, volume routine);
  board inspection (RT6863 marking, jack positions, nearby parts).
- [DS] [Cirrus Logic CS43198 datasheet DS1156F2](https://statics.cirrus.com/pubs/proDatasheet/CS43198_DS1156F2.pdf).
- [WEB] [Head-Fi AP30 showcase](https://www.head-fi.org/showcase/hidizs-ap30-music-boy.29215/) (output power,
  outputs); [Moonstar Reviews](https://moonstarreviews.net/hidizs-ap30-music-boy-review/) and other reviews for
  battery life (listed in [../community/user_feedback.md](../community/user_feedback.md));
  [Ichos review](https://ichos-reviews.com/hidizs-ap30-review/) (RT6863) and his
  [Echo Nano review](https://ichos-reviews.com/fiio-snowsky-echo-nano-review/) (the "SGM amplifier" slip).
- [EM] [iamcheyan/echo-mini-newfw](https://github.com/iamcheyan/echo-mini-newfw) `ETUDE.md`; EchoPod
  ([BasilSkyWalk/echopod](https://github.com/BasilSkyWalk/echopod)) hardware notes.
