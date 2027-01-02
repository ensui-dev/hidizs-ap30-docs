# Recovery: loader USB mode and restoring firmware

Status: draft, 2026-11, updated 2026-12

An AP30 whose firmware does not boot can be recovered from a computer, without opening it. The boot loader lives in a
part of the flash that updates never write, and it has a USB mode ("loader USB mode", a Rockusb device `2207:262d`)
that can read and write the firmware slots. You get into it by holding **D-pad Right + Power with the USB cable
connected**; a hardware reset fires after about 8 s of holding Power, and the loader then sees D-pad Right and stays
in USB mode. From there a Rockusb client writes a known-good image back into slot FW1. This whole path was tested on a
device with a deliberately broken firmware (see [Evidence](#evidence-the-hang-and-recover-test)).

## Contents
- [Before you start](#before-you-start)
- [Enter loader USB mode with the buttons](#enter-loader-usb-mode-with-the-buttons)
- [The ~8 s Power long-press reset](#the-8-s-power-long-press-reset)
- [Enter loader USB mode from the running firmware (software)](#enter-loader-usb-mode-from-the-running-firmware-software)
- [Talk to the loader](#talk-to-the-loader)
- [Restore FW1](#restore-fw1)
- [Leave loader USB mode](#leave-loader-usb-mode)
- [Troubleshooting](#troubleshooting)
- [Evidence: the hang-and-recover test](#evidence-the-hang-and-recover-test)
- [If even this fails](#if-even-this-fails)
- [Open questions](#open-questions)
- [Sources](#sources)

## Before you start

You need:
* a computer with a direct USB 2.0/3.x port (Linux used here; rkdeveloptool also runs on macOS; RKDevTool on Windows
  is untested on the AP30),
* **[ap30-recovery](https://github.com/ensui-dev/ap30-recovery)**, a small Python tool made for this. It writes only inside the two firmware slots and reads
  every write back. Any other Rockusb client needs read LBA (0x14), write LBA (0x15), per-command timeouts and read-back;
  rkdeveloptool is not a good choice for reads and writes here, see [Troubleshooting](#troubleshooting),
* a known-good image: either your own backup of FW1 ([backup.md](backup.md)) or an official update file
  (`HIFIYFnn.IMG`, whose first 0x1C00000 bytes are exactly what the updater puts into a slot),
* a charged battery.

> **Warning**
> * This procedure writes to the flash. Write **only** to loader LBA 0 (FW1) or loader LBA 0xF000 (FW2).
> * **Never write physical sectors 0..0x1FFF** (the IDB area). The two LBAs above do not touch it, but the loader does not
>   protect it: a wrong, very large LBA can reach it [AP30, code]. **Never run `rkdeveloptool ef`. Never `db` / `ul` a loader.**
> * **Read back and compare every write.** The loader answers "good" even when a write failed [AP30, code].
> * Enter loader mode with the cable already in the **computer**, and leave it there for the whole procedure. If a write fails, do not reset or unplug: the loader is still
>   running and the same write can simply be repeated.
> * Recovery path if anything below goes wrong: this page itself. The loader is never touched by these steps, so loader
>   USB mode stays available.

## Enter loader USB mode with the buttons

Works from any state: player running, hung, black screen, or switched off [AP30, device-proven].

1. Connect the USB cable to the computer you will use, not to a charger, and leave it in until you are done. (The loader
   only works while it sees USB power.)
2. Press and hold **D-pad Right**.
3. While still holding D-pad Right, press and hold **Power**.
4. After about **8 s** the player resets (on Linux, `dmesg` shows `USB disconnect`). **Release Power now**, but **keep
   holding D-pad Right**.
5. The host first sees a ~2 s full-speed device that fails to enumerate (`-71` / `-110` errors). Ignore it: it appears
   on every boot with USB power and is not loader mode.
6. Then a **high-speed** device `2207:262d` appears (Linux: `new high-speed USB device … idVendor=2207,
   idProduct=262d`). Release D-pad Right. The screen stays black.
7. Check: `rkdeveloptool ld` lists `Vid=0x2207,Pid=0x262d … Loader`, or a Rockusb TEST_UNIT_READY returns status 0.

Why it works: the loader samples the key ladder about 500 times before booting; if the 0 V slot (D-pad Right) stays
pressed and VBUS is present, it enters USB mode instead of booting [AP30, loader code]. Releasing D-pad Right together
with Power can make the check fail and boot the (possibly broken) firmware again; just repeat [AP30, device]. Holding
Power longer than needed triggers another reset ~8 s later, so let go of Power after the first one [AP30, device].

**Don't pull or move the cable in loader mode.** When USB power goes away, the loader stops until the player is
reset [AP30, loader code]. Plugged in again it still shows up as `2207:262d`, but it no longer carries out commands: they time out. This was seen
once, when a player was put into loader mode on a phone charger and then moved to a computer [AP30, one unit]. If the
loader shows up but doesn't answer, do the button steps again with the cable in the computer.

## The ~8 s Power long-press reset

| Fact | Tag |
|---|---|
| Holding Power alone resets the player after **~8 s** (countdown timer measurement; earlier stopwatch estimates of ~10 s were too long) | [AP30, measured] |
| It **repeats** for as long as Power stays held (~10.5 s apart in host logs = 8 s hold + power-down/up time) | [AP30, measured] |
| It works the same with the loader running, with the stock firmware running, and with a hung firmware: it is **hardware**, independent of software | [AP30, measured] |
| It is a power-on-class reset: it clears the loader's boot marker in `PMU_SYS_REG3` (a soft reset would keep it) | [AP30, measured + loader code] |
| Which part implements it (PMU logic inside the SoC, like the RKNanoC's documented 8 s PLAYON power-off, or an external part) is not known | [?] |
| With D-pad Right held through it and USB connected, the loader enters USB mode; without D-pad Right it boots FW1 | [AP30] |

Do not confuse it with the firmware's own power key handling: in the stock firmware a 2 s hold shows the goodbye
screen and powers off; holding on through that leads to the 8 s hardware reset [AP30]. Power hardware:
[../hardware/power.md](../hardware/power.md).

## Enter loader USB mode from the running firmware (software)

The stock firmware, connected in **File Transfer** mode (USB disk `071b:3203`, INQUIRY vendor "HIFI MP3"), accepts
Rockchip's vendor SCSI command [AP30, firmware analysis]:

| CDB (10 bytes) | Effect |
|---|---|
| `FF E0 FF FF FF FE 00 01 00 00` | reply, USB disconnect, write marker `0x18AF` to `PMU_SYS_REG3`, reset → loader USB mode |
| `FF E0 FF FF FF FE 00 00 00 00` | reply, disconnect, jump to the mask-ROM USB entry → **mask ROM mode: do not use** |
| `FF E0 FF FF FF FF 00 0C 00 00` (data-in 12 bytes) | read-only "info": u16 loader version (0x0416) + u32 firmware version (major<<24 \| minor<<16 \| rev) |
| `FF E0 FF FF FF FC 00 10 00 00` (data-in 16 bytes) | read-only constant block |

Read-only commands ("info", "id") **work on the device** [AP30]. The loader-mode command was sent in early tests: the
firmware obeyed (black screen), but the high-speed `2207:262d` device did not appear; at that time the full-speed burst
was mistaken for the loader, and re-plugs and hub power cycles may have interfered [AP30]. **Three more tries with V1.8.3
on 2027-01-02 ended the same way:** the screen went black, the disk left USB, and no loader appeared within 60 s (first try) or about 30 s (the other two);
re-plugging the cable changed nothing [AP30, one unit, one Linux laptop]. Holding Power for about 8 s started the player normally again. The likely cause: the firmware puts the USB PHY to sleep when it shuts USB down and does not wake it before this restart
[AP30, code of V1.7.8; ?]. The loader code says `0x18AF` leads to USB mode and leaves the
marker `0x18EF`, so one extra loader-mode boot would follow [AP30]. **With the official firmware, use the button entry;** it is proven.

A custom firmware can take the same way: with the USB settings put back and the watchdog stopped first, it reached loader mode without buttons every time
[AP30, one unit, 2027-01-02; [details](../firmware/boot_loader.md#interaction-with-the-stock-firmware)]. This only helps while a firmware still runs. **For a
player that does not start, D-pad Right + Power is the way.**

> **Warning:** the parameter `00 00` instead of `00 01` sends the player into mask-ROM USB mode, which needs a loader
> download to do anything. Recovery from it: the ~8 s Power long press (a power-on-class reset) should return to a normal
> boot [?]. Do not try it.

## Talk to the loader

Gotchas found on Linux [AP30]:

* **Turn off USB autosuspend before you enter loader mode**: `echo -1 | sudo tee /sys/module/usbcore/parameters/autosuspend`.
  If the loader is already running, do the button steps again afterwards instead of re-plugging the cable.
  Otherwise the idle loader is suspended after ~2 s and the kernel's reset-on-resume knocks it off the bus
  (rkdeveloptool: "creating comm object failed").
* Most rkdeveloptool commands need root (`rci`, `rfi`). `ld` works without.
* **At most 16 sectors (8 KiB) per command, for reads and writes.** 128-sector reads wedged the loader (no data, then no
  more commands) [AP30, measured]: its transfer buffer has no size check, and from about 60 sectors on a transfer
  overwrites its stack [AP30, code].
* rkdeveloptool uses infinite USB timeouts; its `rl` hung forever once. A client with timeouts, which drains stale data
  on open and retries a garbled read once, is safer.
* Read-only checks: READ_CHIP_INFO → `C262` `USBC`; READ_FLASH_INFO → 983,040 sectors; READ_LBA 0, 1 sector →
  `RKnanoFW` at offset 0x1F8 (the FW1 header).

## Restore FW1

**With [ap30-recovery](https://github.com/ensui-dev/ap30-recovery)**, in loader USB mode and with autosuspend off (above):

```
python3 ap30_recovery.py check HIFIYF23.IMG
sudo python3 ap30_recovery.py restore HIFIYF23.IMG
sudo python3 ap30_recovery.py restart
```

`check` needs no player: it says whether the file is whole and which official release it is. `restore` asks before it writes,
reads every piece back and compares the whole slot at the end. If it stops halfway, leave the cable in and repeat the same
command. It also takes your own backup: give it the backup's `flash.bin` (so far only tried in the tool's simulated tests, not on
a player). After the button entry, `restart` usually comes back in the
loader and the screen stays black: send it once more ([why](#leave-loader-usb-mode)).

Tested on one player on 29 December 2026: a full backup and its comparison with the player (about 7 minutes each), a restore of the
official `HIFIYF23.IMG` (81 seconds) and of a small unofficial image. Each time the second `restart` started the firmware [AP30].

The same by hand, with another client:

> **Warning**
> * Target: **loader LBA 0 (FW1)** only, 0xE000 sectors. Never any LBA outside the FW slots, never the hidden area.
> * Do not unplug or reset while writing. If the client reports a write or verify failure, run the same write again.
> * Recovery path: if the restored image still does not boot, you are still one button entry away from loader mode.

1. Enter loader USB mode (above). Check with TEST_UNIT_READY.
2. Prepare the image: the first **0x1C00000 bytes** (28 MiB = 0xE000 sectors) of an official update file, or your FW1
   backup. Both have `RKnanoFW` at offset 0x1F8 and a header copy at `header.size`
   ([../formats/rknanofw_container.md](../formats/rknanofw_container.md)).
3. Write it with WRITE_LBA starting at **LBA 0**, in 16-sector chunks, reading back and comparing every chunk.
   (rkdeveloptool equivalent: `rkdeveloptool wl 0 <file>`; not tested on the AP30. Its "success" proves nothing, because the loader reports every write as good: read back and
   compare.)
4. Read the whole slot back (0xE000 sectors from LBA 0) and compare it with the file. For V1.7.8 the SHA-256 of the
   slot equals the SHA-256 of the official file's first 0x1C00000 bytes (`1c5db427…dc4912473`) [AP30]. For V1.8.3 that part of the official file has the
   SHA-256 `b8638339…9edb42d` [AP30, file].
5. Optional: do the same for FW2 (LBA 0xF000). Not needed for booting (the loader uses FW1 whenever FW1 passes its
   check), and the stock firmware reads its resources from FW1 anyway [AP30].
6. Leave loader USB mode (next section). Expect the normal boot; with the cable in, the "USB Mode" selection screen.

A full-slot write and verify of 57,344 sectors ran on the device without a single retry, for both slots [AP30].

**Alternative without a computer write:** if the player still boots far enough to run the stock updater (for example
only images are wrong), just copy an official update file to the internal storage
([installing_firmware.md](installing_firmware.md)).

## Leave loader USB mode

* **Rockusb DEVICE_RESET, sub-code 0** (rkdeveloptool `rd`). After a button entry the first reset usually comes back in
  loader mode (the button entry leaves the marker `0x18EF`, which grants one more loader-mode boot); the **second** reset
  boots the firmware [AP30, observed: resets 1 and 3 returned to the loader, 2 and 4 booted].
* **Always works:** with D-pad untouched, hold **Power alone ~8 s** until the reset; the loader then boots FW1 [AP30].
* Use sub-code 0 only. The AP30's loader ignores the sub-code [AP30, code]; in rkdeveloptool's definitions 2 = power off
  and 3 = reset to mask ROM [WEB].
* Unplugging does not leave loader mode: the loader prints "power down" and spins, the player stays powered with a black
  screen until the long-press reset [AP30 loader code; the battery-only case is not yet measured].

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Only a full-speed device with `-71` / `-110` / `-32` errors, then nothing or the firmware | that is the ~2 s pre-boot burst, not loader mode. D-pad Right was released too early, or no VBUS. Repeat, keep D-pad Right held until `2207:262d` |
| `2207:262d` appears, then vanishes when a tool opens it | USB autosuspend: turn it off, then do the button steps again |
| `2207:262d` appears, but every command times out | The loader lost USB power at some point, for example when the cable was moved from a charger to the computer: do the button steps again with the cable in the computer |
| "Overflow" or garbled data on the first command | stale data after a reset or suspend; drain the endpoint and retry once |
| Read hangs | rkdeveloptool `rl` (infinite timeout) or reads larger than 16 sectors; use a client with timeouts and 16-sector reads |
| Player stays black after leaving loader mode | the first DEVICE_RESET returned to the loader: reset again, or hold Power ~8 s |
| The firmware starts, but the computer shows no player, or one error `-110` | not a failed restore: the player is waiting at its "USB Mode" screen. Choose **File Transfer** there, or wait: after about a minute it goes on by itself [AP30] |
| Hub problems | a USB hub's port power cycle can knock the loader out; use a direct port [AP30] |
| Unsure whether host or player | the full-speed/high-speed pattern was the same on two different laptops: it is the player's behaviour [AP30] |

## Evidence: the hang-and-recover test

The reasoning behind this test, and what it does not show, is told on the research site:
[The hang test](https://ap30re.ensui.dev/experiments/hang_test).

To prove that a non-booting image is recoverable, the following was done on a device in November 2026 [AP30]:

1. **Gate: is the reset really hardware?** With the stock firmware idle in its power-off screen (whose own code can only
   reboot after the key is released), Power was held continuously: the player still reset at ~8 s, and again ~10.5 s
   later while still held. So the reset does not depend on any software.
2. **Write path:** both slots were rewritten with their own bytes (57,344 sectors each, every chunk verified) and re-read:
   identical, SHA-256 = official.
3. **Loader read:** the hidden area was dumped (three identical dumps) and the loader disassembled; it showed the
   D-pad Right + VBUS check runs before any firmware code.
4. **Break FW1:** one sector of FW1 was changed so that the firmware's first instruction became an endless loop. The
   header and its copy were untouched, so the loader's check still passes and the loader boots it; FW2 stayed official.
5. **Boot it:** after DEVICE_RESET (twice, because of the marker), the player went silent: black screen, no USB device,
   for 160 s. No reboot loop, and **no fallback to FW2** (the loader only falls back when FW1 fails its check, not when
   it hangs).
6. **Recover:** D-pad Right + Power. First try: D-pad Right released together with Power → the hung FW1 booted again.
   Second try, D-pad Right held until the device appeared → `2207:262d` loader mode, TEST_UNIT_READY OK.
7. **Restore:** full FW1 write (0xE000 sectors, verified), re-read SHA-256 = official.
8. **Boot:** reset (twice) → stock firmware, File Transfer works, Settings → About shows the original date, playback works.

Result: recovery from a firmware that hangs at its very first instruction is **proven**, with buttons and USB only.
This disproves the earlier community statement that there was "no known way to recover a device that won't boot"
([WEB] <https://github.com/nkahoang/hidizs-ap30-game-emu/blob/main/docs/FINDINGS.md>).

A second test (2026-11-24) broke FW1's magic instead, so that FW1 **fails** the loader's check: after a forced power
cut the loader booted the FW2 copy and the player worked normally; FW1 was then restored and verified [AP30, device]. That
worked because only one byte of FW1's header was changed: the firmware still reads most of itself from FW1, so a really
damaged FW1 is **not** rescued by FW2 [AP30, code].
Details: [../firmware/boot_loader.md](../firmware/boot_loader.md#choosing-fw1-or-fw2-and-the-sticky-fallback).

## If even this fails

This entry needs an intact boot loader **and** a storage chip that answers: the loader sets the chip up before it looks
at the button, without a time limit [AP30, code].

In order [AP30 advice; untested steps marked]:
1. Repeat the button entry and keep D-pad Right held longer after the reset (the check takes ~500 samples).
2. Try another USB port or computer; avoid hubs.
3. **Flat battery** [?]: a hung player stays powered (the loader turned power-hold on). Letting the battery run flat and
   then holding D-pad Right while plugging in should reach the loader, if the player boots from USB power with a flat
   battery (never tried).
4. **Mask ROM** (only if the IDB area itself were destroyed) [EVK, untested on the AP30]: on Rockchip's reference board
   an "upgrade" key shorts the flash clock to ground so the boot ROM finds no boot medium and stays in mask-ROM USB. On
   the AP30 there is no such key; the equivalent is board-level work on an unknown pad (a `CLK` test pad exists, role
   unconfirmed). Mask-ROM mode then needs a loader download; Rockchip's SDK contains an RKNanoD loader v4.04, which is
   not the AP30's loader and has never been run on one [EVK, ?].

The boot ROM can also start from a microSD card when the internal boot area fails, which might become a rescue path
without board-level work. Nobody has tested it on an AP30, and no card image for it exists
([details](../hardware/soc_rknanod.md#boot-rom-and-boot-sources)) [AP30, code].

> **Warning:** step 4 is board-level work on a part without a schematic. A slip can damage the SoC or the flash for
> good. It is only for a player that is already dead, never to "check" something.

![Dark board area with small round pads labelled CLK, G, G and TX, and red, black and white battery wires at the top.](../images/parts/test-pads-tx-clk.jpg)

*Test pads on side B, jacks-at-bottom view: CLK and G pair below the BAT+ pad, a single G, and the solid copper TX pad with a surface trace; battery wires BAT+/BAT-/NTC at the top. [AP30]*

The pads are described in [../hardware/board_ap30.md § Test pads](../hardware/board_ap30.md#test-pads).

## Open questions

* Battery-only behaviour in loader mode (unplugged: the code predicts a powered, stuck player until the long press).
* Where the full-speed burst comes from: by their code, neither the boot ROM nor the loader. Why it was missing once after
  a long press is unknown too.
* rkdeveloptool `wl` on this loader (not tested).
* Which component produces the 8 s reset.

## Sources

* [AP30] measured on a device (button and long-press tests with host logs and a countdown timer, slot rewrites, hidden-
  area dumps, the hang-and-recover test); analysis of firmware V1.7.8 (vendor SCSI commands, reboot path) and of the
  boot loader.
* [EVK] Rockchip RKNanoD reference board guide V2.2 and schematic (upgrade key, boot order); RKNanoD SDK (loader v4.04).
* [WEB] rkdeveloptool, <https://github.com/rockchip-linux/rkdeveloptool>; Rockusb wiki,
  <https://opensource.rock-chips.com/wiki_Rockusb> ([archived copy](https://web.archive.org/web/20260503124531/https://opensource.rock-chips.com/wiki_Rockusb); the site is often unreachable); Echo Mini recovery procedure for comparison,
  <https://github.com/TheMVS/snowsky-echo-mini-recovery>.
* Related: [../firmware/boot_loader.md](../firmware/boot_loader.md), [../firmware/usb_modes.md](../firmware/usb_modes.md),
  [backup.md](backup.md).
