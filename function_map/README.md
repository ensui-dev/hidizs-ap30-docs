# Function map

Status: draft, 2026-12

What is where in the V1.7.8 firmware: 2,202 functions with their address, size and a short description. It is for people
who study the firmware themselves, for example in Ghidra, or who want to look up an address from another page.

| List | Functions |
|---|---|
| [Resident functions](resident.md): drivers, files, drawing, keys, power | 659 |
| [System overlay functions](system_overlays.md): menus, library, playback, USB, pictures, settings | 566 |
| [Game functions](game_functions.md) | 977 |
| [functions.tsv](functions.tsv): all of them as one table for scripts | 2,202 |

## How to read it

* **The names are ours**, not the vendor's. They were chosen from what the code does. "?" (in the table file: `inferred`)
  means that the mechanics are clear but the purpose is our reading of them.
* **The addresses fit V1.7.8 only** (`HIFIYF18.IMG`). The code moved in every other version.
* **Overlay addresses repeat.** Sections share memory windows, so an address needs its section number. Where each section
  lies in the file: [stage3_sections.md](../formats/stage3_sections.md).
* Sizes are in bytes: the function's instructions, without literal pools, jump tables or padding. Some functions that our
  tool had cut short or started late were measured by hand. Three of them (`Fs_CursorStep`, `JpegDec_FitOutput`,
  `FrogCrossing_FillRectClipped`) are given from their first to their last byte, data inside them included.
* An empty description means that we have no checked one yet. The name is then only a hint.
* All functions are Thumb code: a pointer to one has bit 0 set, so it is the address plus 1.

## What is left out

The firmware has about 5,200 functions. The list leaves out:

* functions we know only by a name from Rockchip's development kit;
* most of core B's decoders, which are known library code: [core_b_codecs.md](../firmware/core_b_codecs.md);
* functions for restarting into recovery modes and for the boot area. The safe way there is in the [recovery guide](../guides/recovery.md).

No firmware code is shown here. How the names were found: [Naming functions](https://ap30re.ensui.dev/method/naming_functions).

## Sources

* [AP30] analysis of firmware V1.7.8.
