# Dummy load and jack breakouts

Status: draft, 2026-11, updated 2026-12

A **dummy load** is a resistor that stands in for a headphone driver: it draws the same current and turns the audio
into heat silently. On a plug breakout (a plug whose contacts lead to screw terminals or solder pads), it lets you
measure, record or scope the AP30's output without anyone wearing headphones. Use it for every audio check: output
level, pitch per sample rate, track-change gaps, and any test image that drives the DAC. The cost is a few resistors
and a plug.

Tags: as in [README.md](README.md).

## Contents

- [Why not headphones](#why-not-headphones)
- [What to get](#what-to-get)
- [Building the load](#building-the-load)
- [Balanced 4.4 mm](#balanced-44-mm)
- [Using it](#using-it)
- [Hearing safety](#hearing-safety)
- [Common mistakes](#common-mistakes)
- [Sources](#sources)

## Why not headphones

- **Ears.** A test image or a malformed file can produce a full-scale signal or a loud pop with no warning. On a
  resistor that costs nothing.
- **Repeatability.** Headphone impedance varies with frequency; a resistor doesn't, so two measurements compare.
- **Measuring.** Instruments clip onto a resistor's leads; they can't clip onto a driver inside an ear cup.

Headphones can still be plugged in for a quick listen with the stock firmware at low volume, but never on your head
while a test image runs.

## What to get

| Item | Spec | Band |
|---|---|---|
| Resistors | **33 Ω** (the nearest standard value to 32 Ω), metal film, **0.5 W or more**; 2 for 3.5 mm, 2 more for 4.4 mm | very low |
| 3.5 mm plug breakout | TRS (3-pole) male plug to screw terminals or solder pads | very low |
| 4.4 mm plug breakout (if available) | 5-pole Pentaconn male plug to terminals; harder to find, or make one from a 4.4 mm cable cut open | low |
| Extras | short hook-up wire, a small piece of perfboard or a terminal block | very low |

**Why 0.5 W:** the vendor rates the outputs at 61 mW per channel (3.5 mm) and 137 mW per channel (4.4 mm) into 32 Ω
[WEB, [audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md)]. A 0.25 W resistor survives that, but with no margin for
a test image that misbehaves; 0.5 W or 1 W resistors stay cool. A 16 Ω or 300 Ω load is useful later to see how the
output behaves with other headphones.

## Building the load

3.5 mm single-ended (TRS: **T**ip = left, **R**ing = right, **S**leeve = ground):

```
  plug tip (L)  ──── 33 Ω ────┐
                               ├──── plug sleeve (GND)
  plug ring (R) ──── 33 Ω ────┘
```

1. Solder or screw one resistor between tip and sleeve, and one between ring and sleeve.
2. Leave the resistor leads long enough to clip a meter probe, a scope probe or an attenuator onto them.
3. Check with the meter before first use: about 33 Ω tip-sleeve and ring-sleeve, about 66 Ω tip-ring.

## Balanced 4.4 mm

A 4.4 mm balanced plug has five contacts: L+, L−, R+, R−, and ground. In a balanced output **both** wires of a channel
are driven, in opposite phase; neither is ground. The load goes **across** each channel:

```
  L+ ──── 33 Ω ──── L−
  R+ ──── 33 Ω ──── R−
  GND: not connected to the loads
```

- **Never connect L− or R− to ground**, and never connect a single-ended instrument's ground clip to them. That
  shorts one half of the amplifier's output.
- Measure across the load (L+ to L−). A meter's two probes are floating, so that's safe. A USB audio interface or a
  mains-powered oscilloscope has its input ground tied to the computer or mains earth: see
  [audio_recording.md](audio_recording.md#balanced-output) and
  [oscilloscope.md](oscilloscope.md#ground-clip-rule) before connecting one.
- The pin order on a 4.4 mm plug is standardised (tip L+, then L−, R+, R−, sleeve GND), but confirm it on your
  breakout with the meter.

## Using it

1. Plug the breakout into the jack under test, with nothing else connected.
2. Connect the instrument to the load resistor's leads: meter on AC V, the recorder's input through an attenuator
   ([audio_recording.md](audio_recording.md#levels-and-attenuation)), or a scope probe.
3. Volume 0. Start playback. Raise the volume in steps to the level you need.
4. When finished, stop playback and set the volume back before unplugging.

## Hearing safety

- **No headphones on your head while a test image runs, or while you test unusual files** (unusual sample rates,
  broken files, DSD). Use the dummy load.
- **Start every session at volume 0** and raise it in small steps.
- **Don't listen to the load by ear-cup.** If you want to hear a test, plug a cheap speaker or old headphones lying
  on the table, never on your head.
- Full-scale test tones are loud. Prefer −20 dBFS test files ([audio_recording.md](audio_recording.md#test-files))
  unless the check needs full scale.
- A pop at playback start is normal stock behaviour to some degree; a test image can make a much bigger one. The
  load takes it; your ears shouldn't.

## Common mistakes

- **Resistors too small** (1/8 W): they run hot at full volume and drift.
- **Grounding a balanced leg** (see [Balanced 4.4 mm](#balanced-44-mm)).
- **A 3.5 mm TRRS breakout** (4-pole, with a microphone ring) used as TRS: the contacts may not line up with the
  AP30's 3-pole jack. Use a 3-pole plug, or check which contacts are used.
- **Forgetting the load** and measuring open circuit: the reading is a little higher than under load and doesn't
  show how the output holds up under current.

## Sources

- Output power and the two jacks: [audio_amp_rt6863.md](../hardware/audio_amp_rt6863.md) (vendor specification
  [WEB]).
