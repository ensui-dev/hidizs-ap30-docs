# Common problems and what to do

Status: draft, 2026-12

A starting page for AP30 owners, in plain words. Find your problem in the table, and follow the link for the details. Nothing
here needs technical knowledge, except the last part about a player that does not start. The page is about the
official firmware, V1.7.8 and V1.8.3. Which one you have: **Settings → System → About**.

This is an unofficial page. We are not Hidizs and can't help with repairs or guarantees.

Tags in brackets say how we know something: **[AP30]** from the firmware or a real player, **[AP30, code]** read in the firmware
but not tried, **[WEB]** reported by others, **[?]** not certain. More: [conventions](../overview/conventions.md).

## Contents

- [First aid](#first-aid)
- [Music and library](#music-and-library)
- [Covers](#covers)
- [Sound](#sound)
- [Buttons and screen](#buttons-and-screen)
- [Computer, USB and Bluetooth](#computer-usb-and-bluetooth)
- [Updating the firmware](#updating-the-firmware)
- [The player does not start](#the-player-does-not-start)
- [Words you will meet](#words-you-will-meet)
- [Sources](#sources)

## First aid

| Problem | Do this |
|---|---|
| The player is frozen | Hold Power (press the volume wheel in and keep it pressed) for about **8 seconds**. The electronics cut the power by themselves, whatever the software does [AP30, measured on one unit]. Let go, then switch it on as usual |
| "Updating Library…" after that | Normal. The player rebuilds its music list when it was not switched off properly [AP30]. Let it finish |
| How to switch off properly | Hold Power for about 2 seconds until the goodbye picture shows, then let go [AP30] |
| It switches off by itself | Look at **Settings → System → Power Timer**: *Sleep Timer* and *Auto Off*. It also switches off when the battery is low, after the message "Low battery!" [AP30] |

## Music and library

| Problem | Why, and what to do |
|---|---|
| New songs or changed tags don't show | The player does not look for changes by itself. If you **don't use favourites**: pull the microSD card out and put it back while the player is on; it then reads the card again [V1.8.3, inferred from emulation; one owner reports the same]. **This deletes your favourites** (next row). The other way: connect the player to the computer, choose File Transfer and copy at least one file to it; it scans again afterwards [AP30, code]. Whether favourites survive that is not tested [?] |
| My favourites are gone | This happens when you take the microSD card out, even if you put the same card back: the player reads its library again and drops the favourites [AP30, seen on one unit]. Leave the card in. There is no way to get lost ones back. [Details](../firmware/storage_and_filesystems.md#why-favourites-vanish-after-a-microsd-swap) |
| Songs show their file name, not the title | That is how the firmware works: its lists show file names. Rename the files the way you want to see them [AP30, code] |
| Some songs are missing | The library has limits: 7,168 songs, and folders at most 8 levels deep. 500 favourites at most [AP30, code]. [Details](../firmware/storage_and_filesystems.md#the-media-library) |
| A genre shows an artist who doesn't belong there | A fault in the firmware since V1.7.8: each genre's list ends with the first artist of the next genre [AP30, code]. Your tags are fine |
| A file or folder on the card has vanished, or there is a file called "PICTURE OGG" | The firmware makes mistakes when it writes to cards formatted as **exFAT**. It does so mainly when it shows the cover of an **Ogg** file, which it first saves on the card, and when you delete files on the player [AP30, code]. Keep a copy of your music on a computer. FAT32 cards don't have these faults [AP30, code]. If you stay with exFAT: no embedded covers in Ogg files, leave some space free, and delete files with the computer. [Details](../firmware/known_bugs.md#file-system-fat--exfat) |
| One song never plays in shuffle | A fault in the firmware: shuffle never picks the last file of the list [AP30, code] |
| A short gap between two songs of an album | Update to V1.8.3. It plays without a gap, but only from FLAC to FLAC with the same sample rate, bit depth and channels, in normal order [AP30]. Other formats still have a gap. [Details](../firmware/audio_playback.md#gapless-playback-v183) |

## Covers

**The cover stays blank or shows the default picture.** The player shows an embedded cover only if it is at most 600 × 600
pixels, at most 256 KiB, and a "baseline" JPEG (not "progressive") [AP30, V1.7.8 code; V1.8.3 inferred from emulation].

1. On the computer, open the album in a tag editor.
2. Replace the cover with one of **500 × 500 pixels**, saved as a normal (baseline) JPEG.
3. Put the files back on the card.

One owner's album covers were all blank before this and all fine after it [device report, one unit].
[AP30 Library](https://github.com/guillochon/ap30-library) is a browser page, made by others, that finds and repairs such
covers; we have not tested it [WEB]. [Details](../firmware/audio_playback.md#album-art-that-shows)

## Sound

| Problem | Why, and what to do |
|---|---|
| The equaliser presets sound wrong | *Metal*, *Pop*, *Jazz* and *Unique* use the wrong curves because of a fault in the firmware [AP30]. *Normal* and *Bass* are right. *Custom EQ* works, but its labels are wrong (next row). [Details](../firmware/known_bugs.md#playback-engine-eq-and-now-playing-screen) |
| The Custom EQ sliders don't do what they say | The labels are wrong. From left to right they really change **100, 315, 1000, 3150 and 10000 Hz**, and the positions stand for −10, −6, −3, 0, +3, +6 and +10 dB [AP30, code]. Custom also makes everything quieter, so turn the volume up a little. [Details](../firmware/audio_playback.md#equaliser-and-custom-eq) |
| The equaliser does nothing | It is off for files of 24 bits or more, 192 kHz and DSD, and the player does not tell you [AP30, code]. It works for ordinary 16-bit files |
| Too quiet or too loud over the whole range | Try **Settings → System → Gain Adjustment** (low or high gain). Turn the volume down first |

## Buttons and screen

| Problem | Why, and what to do |
|---|---|
| The buttons do nothing when the screen is off | Choose what still works in **Settings → System → Screen-Off Button Settings**. Play / pause works with the screen off only in *All Buttons Enabled* [AP30, code]. [Table](../firmware/display_and_input.md#screen-off-button-settings-key-lock-filter) |
| Only one button wakes the screen | That is how it is made: press Power [AP30] |
| The screen goes dark too soon | **Settings → System → Display → Screen Off**: 15 seconds to 30 minutes |
| Two buttons at once don't work in games | The buttons share one wire, so the player sees only one at a time [AP30]. No setting changes that |

## Computer, USB and Bluetooth

| Problem | Why, and what to do |
|---|---|
| The computer does not see the player | On the player's "USB Mode" screen choose **File Transfer**. If the computer still sees nothing, try another USB cable that carries data. The short cable in the box works in one direction only: the end with the print goes into the phone or computer [WEB, Hidizs statement quoted in a review] |
| Two disks appear | Right: one is the internal storage, the other ("SD") the microSD card [AP30] |
| As a USB sound card it does not charge | The firmware switches charging off in USB audio mode [AP30]. [Details](../firmware/usb_modes.md#charging-in-each-mode) |
| Bluetooth sounds worse than the cable | The Bluetooth part sends in SBC, the basic format, and nothing better [AP30]. It can only send to headphones and speakers, not receive from a phone. [Details](../hardware/bluetooth.md#codec-and-role-limits) |

## Updating the firmware

The short version; [all details here](installing_firmware.md). Charge the battery first.

1. Download the update from the [Hidizs download center](https://www.hidizs.net/pages/download-center). The file is called
   `HIFIYF` with two digits and `.IMG`, for example `HIFIYF23.IMG` for V1.8.3. If you got a ZIP file, unpack it.
2. Connect the player to the computer and choose **File Transfer** on the player.
3. Copy the `.IMG` file to the **internal storage**, not to the microSD card, and not into a folder. Don't rename it.
4. Eject the disk on the computer, unplug, and restart the player.
5. Wait. The picture stands still while it installs; then the player restarts. It deletes the file itself. Do not switch it off.
6. Look at **Settings → System → About** for the new version.

| Problem | Do this |
|---|---|
| Nothing happens and the file is still there | It is in the wrong place or has the wrong name. See step 3 |
| The file is gone but the version is the same | The player could not read the file properly. Download and copy it again. If that fails too: save your files from the internal storage, format it on the player (**Settings → System → Reset → Format**), and copy the update again. That helped the maker of another AP30 project [WEB] |
| Language, gain or other settings changed after the update | Normal: every change of version resets some of them. Set them again. [List](../firmware/ui_and_settings.md#the-configuration-block) |
| The new version is worse | You can go back: install the older file in the same way [AP30, done on one unit] |

**Settings → System → Reset** has three entries. *Factory Reset* clears the settings and both favourites lists, and sets the clock to an old date [AP30].
*Format* erases the internal storage. *Format SD* erases the card.

## The player does not start

1. Charge it for a while with a charger that you know works. With an empty battery it switches off again at once [AP30].
2. Hold Power for about 8 seconds, let go, and press Power again.
3. Take the microSD card out and try again.
4. Does it start as far as a menu? Then install the official firmware again as described above.
5. If the screen stays dark or it stops at the same place each time, the firmware itself may be damaged.

For step 5 there is a way that has worked on a real player: a small program inside the player can receive a new firmware over USB, even when the
normal one doesn't run. It is the [recovery guide](recovery.md). It needs a computer, command-line tools and care,
and at the moment no ready-made, tested tool for the AP30 is published with this documentation. If you have never done
such a thing, ask the shop or Hidizs first.

> **Warning**
> Guides for other players or other Rockchip devices don't fit. Never use a tool's "erase flash" (`rkdeveloptool ef`),
> and never load or upgrade a "loader" (`db`, `ul`). That can destroy the part that makes recovery possible.

If you installed **firmware from somebody else** (Aerogel, plumOS, a modified file), look at that project's own instructions first.

## Words you will meet

| Word | Meaning |
|---|---|
| Firmware | the software inside the player |
| Internal storage | the player's own memory, a disk of its own on the computer |
| Root of a disk | the top level, not inside any folder |
| `.IMG` file | a firmware file for the update |
| Loader | the small program that starts the firmware. Updates never change it |
| FW1, FW2 | the two places inside the player that hold a copy of the firmware |
| Backup | a complete copy of the player's memory, made with a computer: [guide](backup.md) |

More words: [glossary](../overview/glossary.md). Every known fault of the firmware: [known bugs](../firmware/known_bugs.md).

## Sources

* The pages linked in each row; their own sources are listed there.
* [WEB] Reviews and owner reports: [user feedback](../community/user_feedback.md).
