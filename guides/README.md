# Guides

Status: draft, 2026-11, updated 2026-12

Step-by-step procedures for AP30 owners and tinkerers: getting into the boot loader's USB mode, backing up the internal
flash, installing official or custom firmware, changing images and strings, and recovering a player that will not
boot. Every procedure here has been done on a real AP30 unless it says otherwise. Read the safety rules below before
any procedure that writes to the device.

## Pages

| Guide | Writes to the device? | What it is for |
|---|---|---|
| [common_problems.md](common_problems.md) | no | **start here if something is wrong with your player**: common problems in plain words |
| [recovery.md](recovery.md) | yes (FW1 slot) | enter loader USB mode with buttons or software, restore a working firmware with Rockusb write-LBA, the proven hang-and-recover test |
| [backup.md](backup.md) | **no** (read-only) | a complete, verified copy of the internal flash, including the hidden boot-loader area |
| [installing_firmware.md](installing_firmware.md) | yes (through the stock updater) | the official copy-a-file update, downgrades, installing a custom image |
| [change_a_picture_or_text.md](change_a_picture_or_text.md) | only when you install the result | step by step for beginners: change a picture or a menu text and look at it in the emulator |
| [modifying_resources.md](modifying_resources.md) | only when you install the result | changing images and strings in an update image and repacking it correctly |

Suggested order for anyone who wants to experiment: read [recovery.md](recovery.md) → do [backup.md](backup.md) →
try [modifying_resources.md](modifying_resources.md) with a small change → install it with
[installing_firmware.md](installing_firmware.md).

## Global safety rules

> **Warning: read before writing anything to an AP30**
>
> 1. **Never write physical sectors 0x0000-0x1FFF** of the internal flash (the hidden IDB area). It holds the boot
>    loader and its copies. As long as it is intact, the player can always be recovered through loader USB mode. If it
>    is destroyed, only untested mask-ROM methods remain. The LBAs in these guides
>    do not touch it, but **the loader does not protect it**: a wrong, very large LBA wraps round into it, and some other
>    commands address it directly [AP30, code]. Check every LBA before you write.
> 2. **Never run `rkdeveloptool ef`** (erase flash), and **never download or upgrade a loader** (`rkdeveloptool db`,
>    `ul`, or the equivalent buttons of Windows tools such as RKDevTool). Loader blobs for other Rockchip chips do not
>    fit this SoC, and an upgrade writes the IDB area. You do not need a loader download: the AP30's own loader already
>    speaks Rockusb.
> 3. **Make a full backup first** ([backup.md](backup.md)) and keep a copy on another machine.
> 4. **Know the way back before you write:** practise entering loader USB mode (D-pad Right + Power with the USB cable
>    in) on a working player ([recovery.md](recovery.md)). Keep the USB cable connected during any test of a custom
>    image: the button recovery needs USB power.
> 5. Write firmware only to **FW1 (loader LBA 0)** or **FW2 (loader LBA 0xF000)**, with a client that reads every chunk
>    back and compares it. The loader answers "good" to every write, even one that failed [AP30, code].
> 6. Charge the battery first (≥ 60 % is a sensible minimum), use a direct USB port rather than a hub, and do not unplug
>    during a write.
> 7. Use only Rockusb DEVICE_RESET sub-code 0 (the AP30's loader ignores the sub-code [AP30, code], other loaders do
>    not), never send commands you do not know, and do not send the
>    "reboot to mask ROM" vendor command: mask-ROM mode needs a loader download, which rule 2 forbids.

## What can go wrong, and what each case costs

| Failure | Fixed by an official update file? | Fixed through loader USB mode? |
|---|---|---|
| A custom image boots, but images or strings look wrong | yes | yes |
| A custom firmware boots but has no updater | no | yes, button entry |
| A custom firmware crashes or hangs at every boot | no | **yes, button entry with USB connected: proven on a device** |
| The hidden IDB area is overwritten | no | **no**: mask ROM only (needs a matching loader blob or board-level work; untested on the AP30) |

All [AP30]. Why the loader is safe from updates: [../firmware/boot_loader.md](../firmware/boot_loader.md).

## Tools mentioned in the guides

| Tool | What it is | Notes |
|---|---|---|
| rkdeveloptool | Rockchip's open-source Rockusb command-line tool, <https://github.com/rockchip-linux/rkdeveloptool> | `ld` (list), `rci`, `rfi` work on the AP30 loader (root needed for most commands). Its `rl` hung once on this loader (it uses infinite USB timeouts). Writes with it were not tested on the AP30 [?] |
| **ap30-recovery** | a small Python tool for backup and restore, <https://github.com/ensui-dev/ap30-recovery> | made for the AP30: per-command timeouts, every write read back, writes only inside the two firmware slots. Linux; other systems untested |
| a Rockusb client with read/write LBA and timeouts | any small program that sends Rockusb CBWs over libusb (e.g. a Python script using pyusb) | what was used for the backup and restore on the device; needs: per-command timeouts, at most 16 sectors per read or write, read-back after each write chunk, 528-byte replies for READ_SECTOR |
| a SCSI pass-through tool | e.g. `sg_raw` from sg3_utils on Linux | to send the vendor command that reboots the stock firmware into loader mode; that command did not lead to loader mode on the AP30, so this is only for experiments |
| RKDevTool (Windows) | Rockchip's Windows GUI; contains an RKNano device class and knows PID 262D | not tested on the AP30; never use its erase, "upgrade firmware" or loader-download functions |
| Rockbox `rknanoutils` (`rkboottool`) | parses the RKnanoFW container, <https://github.com/Rockbox/rockbox/tree/master/utils/rknanoutils/rkboottool> | for reading image files on a PC |

Background on Rockusb: <https://opensource.rock-chips.com/wiki_Rockusb> ([archived copy](https://web.archive.org/web/20260503124531/https://opensource.rock-chips.com/wiki_Rockusb); the site is often unreachable).

## Sources

* [AP30] procedures done on a device (loader entry, full backup, slot rewrites, hang-and-recover test, official and
  custom installs, downgrade).
* [WEB] rkdeveloptool, Rockusb wiki, Rockbox.
