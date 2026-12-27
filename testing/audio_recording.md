# Audio recording and spectrum analysis

Status: draft, 2026-11, updated 2026-12

Recording the AP30's output on a computer and looking at it in an audio editor shows what the stock firmware really
outputs:

- whether each sample rate plays at the right **pitch**;
- how the **level** changes with the gain setting;
- how long the **gaps and fades** are at track changes.

The tools are a USB audio interface (or any clean line input), a resistive attenuator, a free audio editor
(Audacity) and a few generated test files. This page covers the equipment, safe levels, making test files, and
the three measurements.

Tags: as in [README.md](README.md).

## Contents

- [What it answers for the AP30](#what-it-answers-for-the-ap30)
- [Choosing an input](#choosing-an-input)
- [Levels and attenuation](#levels-and-attenuation)
- [Balanced output](#balanced-output)
- [Test files](#test-files)
- [Recording settings](#recording-settings)
- [Pitch per sample rate](#pitch-per-sample-rate)
- [Output level](#output-level)
- [Gaps at track changes](#gaps-at-track-changes)
- [Common mistakes](#common-mistakes)
- [Safety](#safety)
- [Sources](#sources)

## What it answers for the AP30

| Question | Known so far | Status |
|---|---|---|
| Do 11.025 / 22.05 / 64 / 128 kHz files play at the right speed? | the Echo Mini (same code base) measured failures at some of these rates [EM]; the AP30's clock tables are identical [AP30]. A test image measured 44.1 / 48 / 88.2 / 96 / 192 kHz exact and 176.4 kHz 0.68 % fast [measured] | open for the remaining rates; a stock recording confirms the 176.4 kHz error |
| Is 64 kHz additionally mis-clocked? | a ÷2 divider in the I2S setup is suspected [AP30, ?] | open |
| Level at "low" gain | a register value the DAC datasheet calls reserved [AP30 + DS] | open |
| Gap and fade at track changes | V1.7.8 fades each track out over ~250 ms and leaves a gap (estimated ~100-280 ms) [AP30, code]; V1.8.3 is gapless for FLAC → FLAC with the same format [AP30, device] | open: measure |

Background: [audio_dac_cs43198.md § Open questions](../hardware/audio_dac_cs43198.md#open-questions),
[audio_playback.md](../firmware/audio_playback.md).

## Choosing an input

| Band | Option | Good for | Limits |
|---|---|---|---|
| very low | a computer's built-in line input (blue 3.5 mm socket on desktops) | pitch and gaps | noisy; many laptops have only a mic input |
| very low | a USB "sound card" dongle with a mic input | pitch and gaps, with a large attenuation | mic inputs clip at tens of millivolts; mono on many |
| low to medium | **a 2-channel USB audio interface with line inputs** (24-bit, 96 or 192 kHz) | all three measurements | the recommended choice |
| medium to high | an audio analyser interface or a measurement ADC | distortion and noise figures | beyond what these checks need |
| any | a phone with a line-in adapter | pitch and gaps only | automatic gain control and mic-level inputs make levels meaningless |

Interfaces from makers such as Behringer, Focusrite, M-Audio, MOTU, Native Instruments or Steinberg all have
suitable line inputs. Use the **line** input (often the jack part of a combo socket, or a switch marked
"Line / Inst"), with the gain knob at minimum and any **Inst/Hi-Z** switch off.

## Levels and attenuation

The AP30's 3.5 mm output can reach about 1.4 V RMS into 32 Ω (61 mW, vendor figure), and the DAC's high-gain full
scale is 2 V RMS [WEB + DS, [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md)]. Typical inputs:

| Input | Clips at about | Connect the AP30 how |
|---|---|---|
| interface line input | 1-5 V RMS (check the manual's "max input level") | directly across the load, at moderate volume; or through a 10:1 attenuator for full volume |
| computer line in | about 1-2 V RMS | through a 10:1 attenuator |
| mic input | 10-100 mV RMS | through a 100:1 attenuator |

A resistive attenuator, built across the load (values are not critical):

```
  AP30 tip (L) ──┬── 33 Ω load ── sleeve (GND)
                 │
                 └── R1 ──┬── to input (L)
                          │
                          R2
                          │
  sleeve (GND) ───────────┴── to input ground

  10:1 (−20 dB):  R1 = 9.1 kΩ,  R2 = 1 kΩ
  100:1 (−40 dB): R1 = 10 kΩ,   R2 = 100 Ω
```

Repeat for the right channel. Start with the AP30 at volume 0 and the interface gain at minimum; raise the AP30
volume until the recording peaks around −12 dBFS. If the interface's clip light comes on, turn down.

## Balanced output

For the 4.4 mm output the two wires of a channel are both driven, and most audio-interface inputs share their ground
with the computer. **Don't connect the interface's ground to L− or R−**: that shorts half of the amplifier.

- If the interface has **balanced line inputs** (TRS jacks): connect L+ to the input's tip, L− to its ring, and
  leave the sleeve unconnected, or connect it to the AP30's 4.4 mm ground contact, never to L− or R−.
- With unbalanced inputs only: measure the 3.5 mm output instead; the firmware, DAC and pitch questions are the
  same for both jacks.

## Test files

Make them with [SoX](https://sox.sourceforge.net/) (command line) or Audacity (Generate → Tone, then export with
the project rate set to the wanted sample rate). SoX examples:

```sh
# 1 kHz sine, -20 dBFS, 30 s, at each sample rate (FLAC, 24 bit)
for r in 8000 11025 16000 22050 32000 44100 48000 64000 88200 96000 128000 176400 192000; do
  sox -n -r $r -b 24 tone_1k_${r}.flac synth 30 sine 1000 vol -20dB
done

# 400 Hz version for multimeter AC readings
sox -n -r 44100 -b 16 tone_400_m20.wav synth 30 sine 400 vol -20dB

# gapless test album: one continuous sine cut into five 10 s tracks
sox -n -r 44100 -b 16 long.wav synth 50 sine 1000 vol -20dB
sox long.wav track.wav trim 0 10 : newfile : restart
```

The last command writes `track001.wav` … `track005.wav`. Convert them to FLAC and MP3 too (`sox track001.wav
track001.flac`; for MP3 use an encoder such as LAME with its gapless information).
Give the files track numbers in their tags so the player plays them in order.

Check each file in the editor before using it: the rate, the length and a clean sine.

## Recording settings

- Record at **96 kHz or 192 kHz, 24-bit**, stereo. A higher recording rate shows timing to a finer resolution and
  avoids aliasing for high-rate test files.
- Turn off any processing in the interface's software and the computer's sound settings (noise suppression,
  "enhancements", automatic gain).
- In Audacity: set the project rate (bottom left) to the recording rate, choose the interface as the recording
  device, and record a few seconds of silence first to check the noise floor.

## Pitch per sample rate

1. Load the `tone_1k_*` files on a microSD card or the internal storage.
2. Connect the 3.5 mm output through the load and, if needed, an attenuator.
3. Play each file for 10 s and record it.
4. In Audacity: select 5 s in the middle of the tone, then **Analyze → Plot Spectrum**. Set **Size** to 65536 and
   **Function** to Hann window. Move the cursor over the peak and read the frequency.
5. Compare with 1000 Hz:

| Reading | Meaning |
|---|---|
| 1000 Hz (± a few Hz) | correct speed |
| a fixed ratio off (for example 1088 Hz, ratio 1.088 = 48000 / 44100) | the file is played at the wrong rate (44.1 k-family file at a 48 k-family clock, or the reverse) |
| 500 or 2000 Hz | an extra ÷2 or ×2 in a clock divider |
| several peaks, or a smeared peak | resampling, dropped samples, or clicks: look at the waveform |

A more precise reading: zoom in on the waveform, select exactly 100 cycles and read the selection length (set the
selection toolbar to "samples"); frequency = 100 × recording rate / length in samples.

Report a table: file rate, measured frequency, ratio.

## Output level

The recorder measures **relative** levels well (the difference between two settings), but not absolute volts
unless it is calibrated. For the absolute value use the multimeter
([multimeter.md](multimeter.md#output-level-ac-volts)).

1. Play the −20 dBFS 1 kHz file at maximum volume, gain "high". Record 5 s.
2. Change Settings → Gain to "low". Record 5 s at the same volume, without touching the interface gain.
3. In Audacity, select each part and use **Analyze → Contrast**, which shows the RMS level of
   each selection: the difference in dB is the gain step.

## Gaps at track changes

1. Copy the five-track gapless album, in WAV, FLAC and MP3 versions, to the internal storage, and another copy to the
   microSD card.
2. Play each album from track 1 and record across all five track changes.
3. In Audacity, at each track boundary:
   - Zoom in until single samples are visible.
   - Select the silent stretch (flat line). The selection toolbar shows its length; set it to "hh:mm:ss + milliseconds"
     or samples.
   - Note the fade: the stretch before the silence where the sine's amplitude falls.
4. Report per format and source: gap length, fade length, and whether a click is visible.

On V1.8.3, FLAC → FLAC with the same rate, bit depth and channels should show no gap and no fade [AP30, device];
every other combination keeps a fade and a gap [AP30, code].

## Common mistakes

- **Recording through a mic input without attenuation**: everything clips flat. Use a line input or a 100:1
  attenuator.
- **Leaving automatic gain or "enhancements" on**: levels and timing are altered.
- **A small FFT size**: with 1024 points the frequency resolution is too coarse to see a 1 % error. Use 65536.
- **Measuring pitch on a full-scale tone that clips somewhere**: harmonics appear; use −20 dBFS.
- **Changing the interface gain between two level recordings**: the comparison is lost.

## Safety

- **Ears:** this setup needs no headphones; if you monitor the recording, use the interface's own headphone output
  at low volume, never the AP30's output directly.
- **Equipment:** start every connection at volume 0 and raise it while watching the input meters.
- **Balanced output:** never ground a − leg ([Balanced output](#balanced-output)).

## Sources

- Output figures and open questions: [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md),
  [audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md); playback behaviour:
  [audio_playback.md](../firmware/audio_playback.md); Echo Mini rate failures: the clock table in
  [audio_dac_cs43198.md](../hardware/audio_dac_cs43198.md) and [audio_playback.md](../firmware/audio_playback.md).
- [Audacity manual: Plot Spectrum](https://manual.audacityteam.org/man/plot_spectrum.html),
  [SoX](https://sox.sourceforge.net/).
