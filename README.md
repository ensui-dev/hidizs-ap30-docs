# hidizs-ap30-docs

Unofficial, open documentation of the **Hidizs AP30**: hardware, firmware, formats, recovery.

**Read it online: [ap30.ensui.dev](https://ap30.ensui.dev)** (search, sidebar, dark mode), or browse the Markdown here.

Everything known about the **Hidizs AP30 "Music Boy"** digital audio player: its hardware, the chips on its board,
the vendor ("HidizsOS") firmware, its file formats, its boot and recovery paths, its bugs, and related devices and
projects. It is the result of independent analysis of the official firmware images and of the device itself,
cross-checked against public datasheets, the SoC technical reference manual and community research.

This collection is **self-contained**: every link points either to another page in this collection or to a public
web source. Nothing here depends on files outside it.

**How was all this found?** The methods, experiments and evidence behind these pages, the board tracing with a KiCad
project, and the open questions are on the sister site **[ap30re.ensui.dev](https://ap30re.ensui.dev)**.

> **Status:** first edition, being written (2026-11, updated 2026-12). Pages marked *draft* may still change.

## Projects for the AP30

Open-source software that runs on the AP30 or helps you work on it. Each is a separate project with its own licence
and maintainers; details, what each found and how it relates to this collection: [community projects](related/community_projects.md).

| Project | What it is | For whom | Licence |
|---|---|---|---|
| [**Aerogel**](https://github.com/mime-r/aerogel) | replacement firmware with a full music player (library, playlists, album art, many formats), built from ReChord's source. Take a [backup](guides/backup.md) and know the [recovery](guides/recovery.md) first | owners who want a different player firmware | GPL-3.0 |
| [**namix**](https://namix.ensui.dev) | a music player written from scratch for the AP30, built with MUNIX. It is in development: there is no version to install yet, but its website shows how it works | owners who want to see what is coming | GPL-2.0 |
| [**MUNIX**](https://munix.ensui.dev) | free nanokernel written from scratch, with an SDK and a builder for making your own firmware | developers | GPL-2.0 |
| [**ap30emu**](https://ap30emu.ensui.dev) | emulator of the whole player: runs official firmware (your own copy), Aerogel and MUNIX test images | developers, anyone trying firmware without a device | MIT |
| [**More**](related/community_projects.md) | plumOS-AP30, RECHO, amuletOS and AP30 Library | owners who like to try things | see each project |
| [**hidizs-ap30-game-emu**](https://github.com/nkahoang/hidizs-ap30-game-emu) | Game Boy / Game & Watch emulator in a stock game slot | owners, developers | MIT |

Projects for the Snowsky Echo Mini, which uses the same chip and firmware code base, are listed on the same page.
None of these projects is made or supported by Hidizs.

## How to navigate

| If you want to… | Start here |
|---|---|
| solve a problem with your player | [Common problems and what to do](guides/common_problems.md) |
| know what the AP30 is and which versions exist | [overview/device.md](overview/device.md), [overview/firmware_releases.md](overview/firmware_releases.md) |
| know in plain words how long the battery lasts, how loud the player gets and why the screen or a card behaves as it does | [Explained](explained/README.md) |
| understand the hardware | [hardware/README.md](hardware/README.md) |
| understand how the stock firmware works | [firmware/README.md](firmware/README.md) |
| change a picture or a word in the menus | [Change a picture or a text](guides/change_a_picture_or_text.md) |
| read or build the firmware image format | [formats/README.md](formats/README.md) |
| recover a player that won't boot, back it up, or install firmware | [guides/README.md](guides/README.md) |
| measure the board: multimeter, USB-serial, audio and other test equipment | [testing/README.md](testing/README.md) |
| fix album art that stays blank | [album art that shows](firmware/audio_playback.md#album-art-that-shows) |
| see the known firmware bugs and what users complain about | [firmware/known_bugs.md](firmware/known_bugs.md), [community/user_feedback.md](community/user_feedback.md) |
| compare with the Snowsky Echo Mini and other projects on the same chip | [related/README.md](related/README.md) |
| run other firmware or try firmware without a device | [Projects for the AP30](#projects-for-the-ap30), [related/community_projects.md](related/community_projects.md) |
| see how the player was reverse engineered, or do the same with another device | [ap30re.ensui.dev](https://ap30re.ensui.dev) |
| look up a term or a source | [overview/glossary.md](overview/glossary.md), [overview/sources.md](overview/sources.md) |

## Layout

```
README.md                    this page
overview/
  device.md                  the product: specs, SKUs, board photos summary, chip list, timeline
  firmware_releases.md       every known firmware file: dates, versions, hashes, changes between releases
  glossary.md                terms and abbreviations
  sources.md                 every external source (datasheets, TRM, community projects, reviews), with links
  conventions.md             tags, number formats, register notation, how pages are structured
explained/
  README.md                  index of the short pages in plain words
  battery_and_charging.md    play time, what uses power, the battery display, charging, storing the player
  sound_and_loudness.md      what the converter can do, how loud each volume is, safe listening times
  screen_keys_and_card.md    smearing and tearing, brightness, keys and wheel, why not to pull the card
hardware/
  README.md                  block diagram and index
  soc_rknanod.md             Rockchip RKNanoD: cores, memory map, buses, clocks, interrupts, peripherals overview
  soc_peripherals.md         per-peripheral register-level notes (CRU, GRF, PMU, timers, WDT, GPIO, ADC, PWM, DMA, I2C, I2S, UART, SD/MMC, VOP, USB, mailbox)
  dual_core.md               the two Cortex-M3 cores, core-B start/stop, mailbox, shared RAM, accelerators
  board_ap30.md              the AP30 board: pin assignment table, power tree, battery, test pads, chip markings
  photos.md                  teardown photos: annotated board overviews and a close-up of every part
  audio_dac_cs43198.md       Cirrus Logic CS43198: interface, init, registers, filters, gain, volume
  audio_amp_rt6863.md        Richtek RT6863 and the output stage, headphone jacks
  display.md                 panel, controller, init sequence, VOP interface, backlight
  input.md                   key ladder, volume wheel, power key, timing
  storage.md                 internal SD-NAND, microSD slot, flash layout
  usb.md                     USB-C: RKNanoD OTG, the Realtek USB-audio chip, mode switching, charging
  bluetooth.md               JieLi Bluetooth chip and its UART protocol
  rtc.md                     real-time clock
  power.md                   power key hardware, power hold, battery measurement, charging, long-press reset
firmware/
  README.md                  architecture overview and index
  architecture.md            SDK lineage, sections and overlays, tasks/windows/messages, memory use
  boot_loader.md             the boot loader in the IDB area: boot flow, markers, button check, FW1/FW2 choice, loader USB mode
  startup.md                 from reset to the main menu
  audio_playback.md          player flow, decoder selection, track change, gapless behaviour, EQ, fade, DSD
  core_b_codecs.md           the core-B runtime, the mailbox protocol, each codec module
  storage_and_filesystems.md drivers, FAT/exFAT, the media library database and its limits, favourites, bookmarks
  ui_and_settings.md         windows, menus, the settings tree, the configuration block, languages
  display_and_input.md       screen driver, screen-off modes, key handling
  power_management.md        power-off, battery, backlight, watchdog, clock policy
  usb_modes.md               mass storage, vendor SCSI commands, USB DAC hand-over
  bluetooth.md               Bluetooth control from the firmware side
  update_process.md          how HIFIYFnn.IMG updates work, checks, FW1/FW2 writes
  games.md                   the built-in games, including hidden ones
  third_party_components.md  libraries and code the firmware contains, and their licences
  known_bugs.md              firmware bugs found by analysis, with impact and workarounds
function_map/
  README.md                  how to read the map; what is left out
  resident.md                functions that are always in memory: drivers, files, drawing, keys, power
  system_overlays.md         menus, library, playback, USB, pictures, settings
  game_functions.md          the games
  functions.tsv              all of them as one table for scripts
formats/
  README.md                  index
  rknanofw_container.md      the update image: header, blobs, header copy, padding, CRC
  stage3_sections.md         the code/data section table and overlays
  resources.md               images, fonts, string tables, code-page tables
  idb_and_flash_layout.md    the on-flash layout: IDB area, FW1/FW2, partitions
guides/
  README.md                  index + safety rules
  common_problems.md         common problems of owners and what to do
  change_a_picture_or_text.md  step by step: a changed picture or text, seen in the emulator
  recovery.md                loader USB mode, button and software entry, restoring firmware
  backup.md                  full read-only flash backup
  installing_firmware.md     official update, downgrade, custom images
  modifying_resources.md     changing images/strings safely
testing/
  README.md                  index, probing rules, the hardware checks and the tools each needs
  multimeter.md              continuity, DC and AC volts; jack switches, GPIO levels, wiring checks
  audio_load.md              32 Ω dummy load, jack breakouts, hearing safety
  usb_serial.md              3.3 V USB-serial adapter: loader console on the TX pad, Bluetooth link
  usb_power_meter.md         inline USB-C meter: charge and supply current
  audio_recording.md         recording the output: pitch per sample rate, level, track-change gaps
  logic_analyser.md          8-channel analyser with sigrok: DAC I2C / I2S, UART decoding
  oscilloscope.md            optional: storage clock, panel TE, the 8 s reset
  hand_tools.md              probe tips, magnification, tack wires, ESD, opening the case
related/
  README.md                  index
  community_projects.md      projects on the AP30 (Aerogel, MUNIX, ap30emu, ...) and the Echo Mini, what each found
  snowsky_echo_mini.md       the sister device on the same SoC and code base; its firmware history
  rockchip_rknano_family.md  RKNanoC vs RKNanoD, the RKnano SDK, other players on the chip
community/
  user_feedback.md           what owners report: pain points and wishes, counted per source
images/                      teardown photos used by the pages (board/, parts/, other/)
```

## Rules for this collection

1. **Self-contained.** Link only to pages in this collection or to public URLs. Never refer to files, scripts or
   folders outside it.
2. **One topic per page, one home per fact.** A fact is written in full in one place; other pages link to it.
   Every page starts with a one-paragraph summary and a "Contents" list when longer than a screen.
3. **Provenance on every claim:**
   * **[AP30]** confirmed in the AP30 firmware (V1.7.8 unless another version is named) or on the device;
   * **[TRM]** RKNanoD technical reference manual V1.0; **[DS]** a chip datasheet (named);
   * **[EM]** from the Snowsky Echo Mini, not yet checked on the AP30;
   * **[EVK]** Rockchip reference-board / SDK documentation (schematics, guides), not checked on the AP30;
   * **[WEB]** a public web source (linked); **[?]** a guess or an unconfirmed reading.
   Measured values say how they were measured.
4. **Own words only.** Describe behaviour, interfaces, registers, sequences and data layouts in prose and tables.
   No decompiled or disassembled vendor code, no copied SDK source, no vendor images, fonts or text dumps.
   Register/command sequences may be given as data tables.
5. **No personal data.** No owner names, e-mail addresses, serial numbers of a specific unit, personal photos, or
   contents of anyone's backup. Community sources are cited by public URL and public handle only.
6. **Safety first.** Any procedure that writes to the device carries a warning box, the recovery path, and what
   must never be written.
7. **Scope.** The AP30 and everything connected to it. Work on new open-source firmware is documented elsewhere (for example [MUNIX](https://munix.ensui.dev)); the
   [community projects](related/community_projects.md) page lists it.

How to contribute: [CONTRIBUTING.md](CONTRIBUTING.md). How we treat each other: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Security or safety problems: [SECURITY.md](SECURITY.md).

## Licence

The documentation is open so that information about this device stays freely accessible and credited.

* **Text, diagrams and page structure:** [CC BY 4.0](LICENSES/CC-BY-4.0.txt). Reuse, translate, adapt and share,
  including commercially, as long as you credit "hidizs-ap30-docs, the hidizs-ap30-docs contributors", link the source and say if you changed it.
* **Data tables and code snippets** (register, pin, command, format and measurement tables, example code):
  [CC0 1.0](LICENSES/CC0-1.0.txt), so they can go straight into any code under any licence.
* Facts themselves are not copyrightable. Product names belong to their owners; this project is not affiliated with
  Hidizs or any chip vendor. See [LICENSE](LICENSE).

