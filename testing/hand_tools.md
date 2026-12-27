# Hand tools: probes, magnification, soldering, ESD

Status: draft, 2026-11, updated 2026-12

The small tools decide whether a measurement on the AP30 is easy or risky. The board's pads are 0.5-1 mm across,
the SoC is a ball-grid package, and most chips have pins 0.4-0.65 mm apart. This page covers:

- fine probe tips and clips that stay where they're put;
- magnification and macro photos for reading markings and tracing lines;
- a soldering iron for tack wires;
- protection against static.

It also covers opening the case and handling the display flex.

Tags: as in [README.md](README.md).

## Contents

- [Probe tips](#probe-tips)
- [Magnification and photos](#magnification-and-photos)
- [Tack wires](#tack-wires)
- [ESD protection](#esd-protection)
- [Opening and handling](#opening-and-handling)
- [Shopping list](#shopping-list)
- [Sources](#sources)

## Probe tips

| Tool | What it is | Use on the AP30 |
|---|---|---|
| **Fine-tip or needle probes** for the multimeter | sharpened steel tips, 0.5 mm or finer, often with a screw-on cover | every meter check; the standard thick probes slip off small pads |
| **Pogo pins** (spring test pins) on a wire | a spring-loaded pin that keeps pressure on a pad | a few seconds on the `TX` pad, or held in a clamp |
| Mini grabber clips (hook clips) | a sprung hook that closes around a component lead | resistor and capacitor ends, wire tacks; **not** on chip pins with 0.5 mm pitch |
| Helping hands or a probe holder | a weighted base with clamp arms | holds a probe on a pad while both your hands are free |
| SMD test tweezers (for meters) | two-tip tweezers wired as meter leads | resistance of tiny resistors; continuity between two near pads only if you're careful |

Technique: rest the heel of your hand on the table, approach the pad straight down, press lightly. Look at the tip,
not the meter display; use the meter's beeper.

## Magnification and photos

| Tool | Band | Notes |
|---|---|---|
| 10× hand loupe | very low | quick reading of chip markings |
| Head-mounted magnifier or a magnifier lamp | low | both hands free while probing |
| Phone camera in macro mode, or a clip-on macro lens | very low | the best way to trace lines: photograph, zoom in on the screen, mark up |
| USB digital microscope | low | live view on a screen; useful for markings and solder joints |
| Stereo microscope | medium to high | soldering under magnification; more than these checks need |

For tracing a line: photograph the area straight down with even light (a lamp at an angle shows traces through the
solder mask), photograph the other side of the board the same way, mirror one image, and follow traces and vias
between the two. Check every traced connection with the meter before you rely on it. The collection's annotated
photos are in [photos.md](../hardware/photos.md).

**Privacy note for shared photos:** board photos may show a serial-number sticker or a chip's printed serial (for
example the Bluetooth chip's number before the dash). Crop or blur those before publishing.

## Tack wires

A tack wire is a thin wire soldered to a test pad or via so that an instrument can stay connected for a long time.

| Item | Spec |
|---|---|
| Iron | temperature-controlled, a fine conical or small chisel tip, about 300-330 °C for leaded solder |
| Solder | thin (0.3-0.5 mm), leaded 63/37 flows easiest; lead-free needs higher temperature |
| Wire | 30 AWG wire-wrap wire (Kynar), or thin enamelled wire |
| Flux | a no-clean flux pen |
| Tape | Kapton (polyimide) tape for strain relief |
| Cleaning | isopropyl alcohol and a small brush |

Steps:

1. Player off, USB unplugged.
2. Strip 1-2 mm of the wire and tin the end (melt a little solder onto it).
3. Put a touch of flux on the pad. Bare copper pads, such as `TX`, need flux to take solder.
4. Hold the tinned wire on the pad and touch it with the iron for one or two seconds, without pressing. The solder
   melts and wets the pad; lift the iron and hold the wire still for a second.
5. Tape the wire to the board a few millimetres from the joint, so a tug pulls on the tape, not the pad.
6. Check with the meter: continuity from the wire to the pad's expected net, and **no** continuity to `G` or a
   neighbouring pad (unless the net itself goes there).
7. To remove: heat the joint and lift the wire; clean the flux with isopropyl alcohol.

Never heat a pad for long or press on it: thin pads lift off the board, and a lifted pad is hard to repair. Don't
tack to chip pins.

## ESD protection

Static discharge from your body can damage a chip without any visible sign.

| Tool | Band | Notes |
|---|---|---|
| Wrist strap with a 1 MΩ resistor in the cord | very low | clip to a grounded point (the earth of a mains socket via a proper ESD plug, or a grounded mat) |
| ESD mat | low | a dissipative surface for the board, connected to the same ground as the strap |
| Antistatic bags | very low | store the open player in one |

Without a strap: touch a grounded metal object (a radiator, a grounded PC case) before picking up the board, avoid
carpet and synthetic clothing, and hold the board by its edges. Don't work on a plastic surface; it holds charge.

## Opening and handling

- Use plastic opening tools (spudgers, picks), not metal screwdrivers, to separate the case; they don't scratch or
  short anything.
- **Display flex cable:** its connector has a latch flap. Lift the flap first, then slide the cable out. Never pull a
  cable from a closed latch; when refitting, push the cable fully in and close the flap.
- **Battery:** it stays soldered. Don't pierce, bend or squeeze it, and keep metal tools away from its wires.
- The Bluetooth antenna reaches the board through a thin coax pigtail soldered at one end [AP30,
  [board_ap30.md](../hardware/board_ap30.md)]; don't pull on it.

## Shopping list

The minimum kit for all checks except the oscilloscope ones:

| Item | Band |
|---|---|
| fine-tip probe set for the meter | very low |
| two or three pogo pins on wires, or a probe holder | very low |
| a few mini grabber clips | very low |
| loupe or phone macro lens | very low |
| wrist strap | very low |
| temperature-controlled iron, thin solder, flux pen, 30 AWG wire, Kapton tape | low |
| plastic opening tools | very low |

## Sources

- Board layout and parts: [board_ap30.md](../hardware/board_ap30.md), [photos.md](../hardware/photos.md).
